# Distributed Rate Limiter --- Ultimate HLD Interview Notes

> **Core interview mindset**
>
> **Clarify → Scope → Requirements → Estimate → Identify a problem →
> Compare options → Explain why each is good/bad → Make a decision →
> Resolve the next problem.**
>
> Do **not** start by saying: "I will use Redis + Token Bucket + Lua +
> Redis Cluster."
>
> Make every component appear because a requirement or limitation
> justified it.

------------------------------------------------------------------------

## 0. Complete Interview Flow

``` text
1. Clarify Requirements
        ↓
2. Define Scope and Assumptions
        ↓
3. Functional Requirements
        ↓
4. Non-Functional Requirements
        ↓
5. Back-of-the-Envelope Estimation
        ↓
6. Major Design Decisions
   ├── What/whom are we limiting?
   ├── Where should enforcement happen?
   ├── Where should state live?
   └── Which algorithm should we use?
        ↓
7. High-Level Architecture
        ↓
8. APIs / Interfaces / Events
        ↓
9. Data Model + Key Design + TTL
        ↓
10. Deep Dive into Critical Components
        ↓
11. Consistency and Concurrency
        ↓
12. Hot-Path Optimization / Caching
        ↓
13. Scaling
        ↓
14. Reliability / Fault Tolerance
        ↓
15. Security / Abuse Prevention
        ↓
16. Observability
        ↓
17. Bottlenecks + Trade-offs
        ↓
18. Final Architecture + Interview Summary
```

------------------------------------------------------------------------

# 1. Problem Statement

Design a **distributed API Rate Limiter**.

For every incoming request, the system decides:

``` text
Request
   │
   ▼
Rate Limiter
   │
 ┌─┴───────┐
 ▼         ▼
ALLOW     REJECT
 │         │
 ▼         ▼
Backend   HTTP 429
```

Examples:

-   Normal user → 40 requests/minute
-   Premium user → 100 requests/minute
-   Login API → 5 attempts/minute/IP
-   Payment API → 10 requests/second/user
-   External provider → 10,000 requests/second globally

------------------------------------------------------------------------

# 2. Why Do We Need Rate Limiting?

## 2.1 Protect the Backend

``` text
Bad / Heavy User
       │
       │ Millions of requests
       ▼
   Rate Limiter
       │
       ▼
 Application
       │
 ┌─────┼──────┐
 ▼     ▼      ▼
CPU  Threads   DB
overload exhausted overload
```

Without rate limiting, one abusive or buggy client can consume shared
resources and affect legitimate users.

## 2.2 Different Policies for Different Users

``` text
Free User      → 10/min
Normal User    → 100/min
Premium User   → 1000/min
```

## 2.3 Protect Downstream Dependencies

``` text
Order Service
      │
      ▼
Rate Limiter
      │
      ▼
External Payment API
```

Your own system may scale, but a third party may have a strict quota.

------------------------------------------------------------------------

# 3. Clarify Requirements

Before choosing an algorithm, ask what exactly is being limited.

## 3.1 Who Are We Limiting?

Possible identities:

-   User ID
-   IP address
-   API key
-   Tenant
-   Device
-   Service(Suppose Service A making call to external Service like STRIP API)
-   Global traffic

### Trade-off: IP vs User ID

**IP address**

Good: - Works before authentication - Easy to obtain

Bad: - NAT/shared office/mobile networks can share an IP - Multiple
users can consume the same quota - Forwarded IP headers must not be
blindly trusted

**User ID/API key**

Good: - More precise for authenticated APIs - Better tenant/customer
isolation

Bad: - Not available before authentication

### Decision

Use a **configurable identity**.

A layered design may use:

``` text
Unauthenticated request → IP limit
Authenticated request   → User/API key limit
Sensitive endpoint      → Additional endpoint limit
```

------------------------------------------------------------------------

## 3.2 What Are We Limiting?

Examples:

-   All requests
-   Specific endpoint
-   HTTP method + endpoint
-   Login attempts
-   Payment requests
-   Calls to an external dependency(Service A is trying to make Call to Payment provider API)

------------------------------------------------------------------------

## 3.3 What Kind of Limit?

Examples:

-   100 requests/minute/user
-   10 requests/second/API key
-   5 login attempts/minute/IP
-   10,000 requests/second globally

------------------------------------------------------------------------

## 3.4 Are Bursts Allowed?

This is crucial.

Suppose the average rate is 10 requests/second.

Can the user send 10 requests immediately?

If yes, we need an algorithm supporting **controlled bursts**.

------------------------------------------------------------------------

## 3.5 How Accurate Must It Be?

Two very different requirements:

### Approximate

Small boundary errors are acceptable.

### Strict rolling window

Must never exceed exactly 100 requests in any rolling 60-second
interval.

Algorithm choice depends on this answer.

------------------------------------------------------------------------

## 3.6 What Happens When the Limit Is Exceeded?

Usually:

``` text
HTTP 429 Too Many Requests
Retry-After: <seconds>
```

Optionally:

``` text
RateLimit-Limit: 100
RateLimit-Remaining: 15
```

------------------------------------------------------------------------

# 4. Scope and Assumptions

Assume:

> Design a distributed API rate limiter supporting per-user, per-IP and
> per-endpoint rules, configurable policies, controlled bursts, low
> latency, and multiple gateway instances.
> Bonus as Notes : Since if we have single instance of gateway then having local counter works for me but having multiple instance then it
> will cause issue and produce inconsistency
>

A request may match multiple rules.

Example:

``` text
User limit      → 100/minute
IP limit        → 1000/minute
Payment endpoint→ 10/second/user
```

The request is allowed only if all required rules pass.

``` text
      
      Incoming Request
         (IP: 192.0.2.1, User: 42, Path: /payments)
                           │
                           ▼
              ┌─────────────────────────┐
              │  Evaluate Rules Engine  │
              └────────────┬────────────┘
                           │
          ┌────────────────┼───────────────────────────────┐
          ▼                ▼                                ▼
   [ Check IP or IP Rule] [ Check User or User Rule]    [ Check Endpoint or EndPoint rule ]
   192.0.2.1 count   User 42 count     User 42 + /payments count
   vs 1000/min       vs 100/min        vs 10/sec
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                  Did ALL 3 pass?
                 ┌─────────┴─────────┐
                YES                  NO
                 │                   │
                 ▼                   ▼
           Allow Request     Reject (HTTP 429)
                             `Retry-After: 15`
```

------------------------------------------------------------------------

# 5. Rate-Limit Key Design

We need separate state for each identity/resource combination.

General form:

``` text
rate_limit:{rule}:{identity}:{resource}
Alternative rember way
rate_limit:{identityType}:{identity}:{resource}

rule or identityType--> type of limit whether user based/Api key based/Ip based
```

Examples:

``` text
rate_limit:user:user123:POST:/payment
rate_limit:ip:192.168.1.10:POST:/login
rate_limit:apikey:key123:GET:/orders
```

Why?

We do not want:

``` text
All users → One shared counter
```

because one heavy user could consume everyone else's quota.

### Decision

Use a configurable key based on:

-   Rule
-   Identity type/value
-   Resource

------------------------------------------------------------------------

# 6. Functional Requirements

The system should:

1.  Allow or reject requests.
2.  Support different identities.
3.  Support endpoint/API-specific rules.
4.  Support multiple simultaneous rules.
5.  Support configurable policies.
6.  Support different algorithms if required.
7.  Return HTTP 429 when rejected.
8.  Optionally return remaining quota and retry information.
9.  Support dynamic configuration changes.

------------------------------------------------------------------------
# 7. Non-Functional Requirements

## Low Latency

The rate limiter is on the critical request path:

```text
Client → Gateway → Rate Limiter → Backend
```

The rate-limit decision should add **< 5 ms p99 latency**.

Target:

```text
p50 → < 2 ms
p99 → < 5 ms
```

A slow rate limiter directly increases API latency.

---

## High Throughput

The system should support:

```text
Peak Traffic ≈ 100K RPS
```

Therefore:

```text
100K requests/sec
       ↓
100K rate-limit decisions/sec
```

The architecture should support at least **100K rate-limit checks/sec**.

---

## High Availability

Target availability:

```text
99.99%+
```

The rate limiter should not automatically make the entire application unavailable if the limiter temporarily fails.

The failure behavior depends on the API.

### Fail-Open

Allow the request if the rate limiter is unavailable.

Suitable when:

```text
Availability > Strict Rate-Limit Enforcement
```

### Fail-Closed

Reject the request if the rate limiter is unavailable.

Suitable for:

```text
Payments
Security-sensitive APIs
Abuse-sensitive endpoints
```

---

## Horizontal Scalability

The system should be able to scale from:

```text
100K RPS
   ↓
500K RPS
   ↓
1M RPS
```

Rate-limiter instances should scale horizontally:

```text
              Load Balancer
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    Limiter-1   Limiter-2   Limiter-3
        └───────────┼───────────┘
                    ↓
             Redis Cluster
```

Adding more instances should increase throughput without requiring major architectural changes.

---

## Accuracy

The rate limiter should provide **near-exact enforcement** for the selected algorithm.

For example:

```text
Limit = 100 requests/minute
```

We should avoid significant over-admission caused by:

```text
Race conditions
Inconsistent distributed state
Non-atomic updates
```

Some approximation may be acceptable when it provides better:

```text
Latency
Throughput
Availability
```

The acceptable accuracy depends on the API.

---

## Memory Efficiency

The system should support millions of active rate-limit keys.

For example:

```text
10M total users
20% active
     ↓
2M active rate-limit keys
```

The selected algorithm should keep per-key state small enough to fit comfortably in the distributed in-memory store.

Token Bucket is memory-efficient because it stores only a small amount of state per key:

```text
tokensRemaining
lastRefillTimestamp
```

---

# 8. Back-of-the-Envelope Estimation

## 8.1 Traffic / QPS

Assume:

```text
100M requests/day
```

Average RPS:

```text
100M / 86,400
≈ 1,157 RPS
≈ 1.2K RPS
```

For interview simplicity, assume the system is designed for:

```text
Peak RPS ≈ 100K RPS
```

Therefore:

```text
100K requests/sec
       ↓
100K rate-limit decisions/sec
```

The rate limiter should support approximately **100K decisions/sec**.

---

## 8.2 Active Keys / Memory

Assume:

```text
10M registered users
20% active during the rate-limit window
```

Therefore:

```text
Active Keys
= 10M × 20%
= 2M active keys
```

Assume Token Bucket requires approximately:

```text
~100 bytes/key
```

Raw state:

```text
2M × 100 bytes
≈ 200 MB
```

After accounting for:

```text
Redis data-structure overhead
Replication
Metadata
Operational headroom
```

Plan for roughly:

```text
Several hundred MB → ~1 GB+
```

The exact requirement depends on the actual Redis representation and deployment.

---

## 8.3 Active Keys vs Algorithm

### Token Bucket

Stores a small amount of state per active key:

```text
user:101
    ↓
tokensRemaining
lastRefillTimestamp
```

Therefore:

```text
Memory ≈ O(active keys)
```

### Sliding Window Log

Stores multiple timestamps per key:

```text
user:101
    ↓
[t1, t2, t3, t4, t5, ...]
```

Therefore:

```text
Memory ≈ O(active keys × requests/window)
```

At high traffic, Sliding Window Log can consume significantly more memory.

---

## 8.4 Hot Keys

Consider a global rate limit:

```text
Global API Limit = 100K RPS
```

If implemented using one shared key:

```text
global:api
```

then:

```text
100K RPS
    ↓
global:api
    ↓
One Redis shard 🔥
```

Even though we have multiple Redis shards, the same key may be mapped to only one shard.

Example:

```text
Redis Cluster

Shard-1 → global:api → 100K RPS 🔥

Shard-2 → normal traffic
Shard-3 → normal traffic
Shard-4 → normal traffic
```

This is called a **hot key**.

At our initial target of:

```text
100K RPS
```

we should validate whether a single shard can handle the required operations.

If traffic grows toward:

```text
500K → 1M+ RPS
```

a single global key may become a bottleneck.

Possible approaches:

```text
Key partitioning
Local counters + periodic aggregation
Hierarchical rate limiting
Approximate/global counters
```

These approaches introduce trade-offs in:

```text
Accuracy
Complexity
Consistency
```

---

## 8.5 Storage Requirements

The rate limiter requires:

```text
Low latency
High throughput
Atomic updates
TTL / expiration
Distributed access
```

An in-memory distributed store such as Redis is therefore a suitable choice.

High-level architecture:

```text
                Clients
                   ↓
              API Gateway
                   ↓
             Rate Limiter
                   ↓
             Redis Cluster
          ┌────────┼────────┐
          ↓        ↓        ↓
       Shard-1  Shard-2  Shard-3
```

---

## 8.6 Capacity Summary

| Metric | Estimate |
|---|---:|
| Average traffic | ~1.2K RPS |
| Peak traffic | ~100K RPS |
| Rate-limit decisions | ~100K/sec |
| Total users | 10M |
| Active keys | ~2M |
| Raw Token Bucket state | ~200 MB |
| Practical memory planning | Several hundred MB – ~1 GB+ |
| Global hot-key load | Up to ~100K ops/sec |
| Availability target | 99.99%+ |
| Rate-limiter p99 overhead | < 5 ms |
| Growth target | 1M RPS |

---

## 8.7 Interview Mental Model

The Back-of-the-Envelope calculation should flow like this:

```text
Traffic
   ↓
Peak RPS
   ↓
Rate-limit decisions/sec
   ↓
Active Keys
   ↓
Memory Required
   ↓
Redis Capacity
   ↓
Hot-Key Analysis
   ↓
Horizontal Scaling
```

### Key Numbers

```text
100K peak RPS
      ↓
2M active keys
      ↓
~200 MB raw Token Bucket state
      ↓
Several hundred MB – ~1 GB+ practical memory
      ↓
Potential 100K ops/sec on a global key
      ↓
Validate hot-key capacity
      ↓
Scale toward 1M RPS
```

> **Note:** These are interview assumptions used to demonstrate capacity estimation. They are not universal Redis limits.


------------------------------------------------------------------------

# 9. Major Design Decision 1 --- Where Should We Enforce the Limit?

## Option A --- Client-Side Limiting

``` text
Client Limiter → Backend
```

### Good

-   Prevents unnecessary requests
-   Better UX
-   Reduces network traffic

### Bad

Client cannot be trusted.

A malicious client can remove or bypass the limiter.

### Decision

Useful as an optimization, **not primary enforcement**.

------------------------------------------------------------------------

## Option B --- Local Limiter Inside Every Application Instance

``` text
              Load Balancer
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
      API #1      API #2      API #3
      Local       Local       Local
      State       State       State
```

Suppose limit = 10/minute/user.

The user sends:

``` text
API #1 → 10
API #2 → 10
API #3 → 10
```

Total allowed = 30.

### Good

-   Extremely fast
-   No network call
-   Simple

### Bad

State is not shared.

Sticky sessions only partially help and introduce poor load
distribution/failure complexity.

### Decision

Not authoritative for distributed enforcement.

Local state can later be used as a carefully designed optimization, but
not as the primary source of truth for strict distributed limits.

------------------------------------------------------------------------

## Option C --- Separate Rate Limiter Service

``` text
Gateway
   │
   ▼
Rate Limiter Service
   │
   ▼
Backend
```

### Good

-   Independent scaling
-   Reusable
-   Clear separation of responsibility
-   Centralized policy logic

### Bad

-   Extra network hop
-   Extra latency
-   Additional dependency
-   Another bottleneck

### Decision

Useful when rate limiting logic is complex or shared across many
systems, but for the lowest-latency request path, middleware is often
preferable.

------------------------------------------------------------------------

## Option D --- API Gateway / Middleware

``` text
Client
   │
   ▼
Gateway + Rate Limiter
   │
   ▼
Backend
```

### Good

-   Rejects traffic before expensive backend processing
-   Central enforcement point
-   Natural access to auth/API keys
-   Protects backend services

### Problem

Multiple gateway instances still need common state.

### Decision

**Gateway/middleware enforcement + shared state**.

------------------------------------------------------------------------

# 10. Major Design Decision 2 --- Where Should Shared State Live?

## Option A --- Traditional Database

``` text
Gateway → PostgreSQL/MySQL
```

### Good

-   Durable
-   Transactions
-   Familiar consistency mechanisms
-   Supports optimistic and pessimistic locking

### Could We Use Optimistic Locking?

Example idea:

``` text
Read row with version
      ↓
Update WHERE version = oldVersion
      ↓
If update fails → retry
```

### Good

-   Detects concurrent modification
-   No long-held lock

### Bad for this design

At very high QPS:

``` text
Read → update → possible retry
```

creates database traffic and retry contention.

The database remains in the hot path.

### Could We Use Pessimistic Locking?

Example:

``` text
SELECT ... FOR UPDATE
      ↓
Check quota
      ↓
Update
      ↓
Commit
```

### Good

-   Strong mutual exclusion
-   Straightforward correctness model

### Bad for this design

-   Lock contention
-   Waiting requests
-   Higher latency
-   Throughput degradation for hot keys
-   Database connection/transaction overhead

### Why Not Choose Either Here?

This is important:

> Optimistic and pessimistic locking are valid techniques, but they
> solve concurrency inside a design whose storage choice is already
> expensive for our hot path.

Our requirement is:

``` text
Very low latency + very high throughput
```

We are moving away from a traditional database specifically to avoid
per-request database reads/writes and locking overhead.

### Decision

Database is suitable for **configuration/policy storage**, but not
preferred for the high-QPS request-time state.

------------------------------------------------------------------------

## Option B --- Local In-Memory State

Already discussed.

### Good

Fastest.

### Bad

No distributed correctness.

### Decision

Not authoritative state.

------------------------------------------------------------------------

## Option C --- Shared Redis

``` text
Gateway #1 ──┐
Gateway #2 ──┼──► Redis
Gateway #3 ──┘
```

### Good

-   In-memory access
-   Low latency
-   High throughput
-   Shared state
-   TTL support
-   Atomic operations

### Bad

-   Network dependency
-   Operational complexity
-   Availability concerns
-   Hot keys

### Decision

For distributed high-throughput request-time enforcement:

> **Redis/Redis Cluster is the primary rate-limit state store.**

------------------------------------------------------------------------

# 11. Major Design Decision 3 --- Which Algorithm?

We compare alternatives before choosing.

------------------------------------------------------------------------

## 11.1 Fixed Window Counter

Example:

``` text
Limit = 5/minute
```

``` text
10:00 ───────── 10:01 │ 10:01 ───────── 10:02
       max 5                    max 5
```

Implementation can use a counter plus expiry.

### Good

-   Very simple
-   Low memory
-   Fast

### Bad --- Boundary Burst

``` text
10:00:59 → 5 requests
10:01:01 → 5 requests
```

10 requests in approximately 2 seconds.

### Decision

Good when approximate/simple limiting is acceptable.

------------------------------------------------------------------------

## 11.2 Sliding Window Log

Store request timestamps.

``` text
09:59:50 ─────────────────── 10:00:50
             ●       ●       ●
```

### Good

-   Accurate rolling-window semantics
-   No boundary burst problem

### Bad

-   Store every request timestamp
-   High memory at scale

### Decision

Choose when strict rolling-window accuracy is essential.

------------------------------------------------------------------------

## 11.3 Sliding Window Counter

Store counts for adjacent windows and calculate weighted usage.

``` text
Previous Window     Current Window
Count = 80          Count = 10
       │                 │
       └──── weighted ───┘
                 ↓
          Effective Count
```

### Good

-   Low memory
-   Better than fixed window
-   Approximate rolling semantics

### Bad

Approximation assumes traffic distribution within the window.

### Decision

Good when approximate rolling-window semantics are required.

------------------------------------------------------------------------

## 11.4 Token Bucket

Parameters:

``` text
Capacity    = maximum burst
Refill Rate = tokens added per unit time
```

Example:

``` text
Capacity = 10
Refill   = 2 tokens/second
```

Each request consumes one token.

``` text
Request
   │
   ▼
Token available?
 ┌─┴─────┐
Yes       No
 │         │
 ▼         ▼
Consume   Reject
Allow     429
```

### Good

-   Low memory
-   High throughput
-   Controlled bursts
-   Controls long-term average rate
-   Small state per key

### Bad

-   Capacity/refill tuning required
-   Does not enforce exact rolling-window semantics

### Decision

Our requirements explicitly allow controlled bursts.

> **Choose Token Bucket.**

------------------------------------------------------------------------

## 11.5 Leaky Bucket

Requests enter a queue and leave at a fixed rate.

``` text
Requests → Queue → Fixed Drain Rate → Backend
```

### Good

-   Smooths output
-   Protects downstream systems requiring stable traffic

### Bad

-   Requests wait
-   Increased latency
-   Queue overflow policy required

### Decision

Good for traffic shaping/smoothing, not our primary synchronous API
limiter.

------------------------------------------------------------------------

## Algorithm Selection Table

  Requirement                  Preferred Algorithm
  ---------------------------- ------------------------
  Simple approximate limit     Fixed Window
  Exact rolling window         Sliding Window Log
  Approximate rolling window   Sliding Window Counter
  Controlled bursts            Token Bucket
  Smooth downstream output     Leaky Bucket

### Final Decision

``` text
Controlled bursts
+ Low memory
+ High throughput
+ Reasonable accuracy
        ↓
Token Bucket
```

------------------------------------------------------------------------

# 12. Final High-Level Architecture

``` text
                              ┌─────────────────────┐
                              │   Config Service    │
                              │ Rules / Policies    │
                              └──────────┬──────────┘
                                         │
                              Push / Poll / Refresh
                                         │
        ┌────────────────────────┬───────┴───────┬────────────────────────┐
        ▼                        ▼               ▼                        ▼
     Gateway #1               Gateway #2      Gateway #3               Gateway #N
   ┌─────────────┐          ┌─────────────┐ ┌─────────────┐          ┌─────────────┐
   │ Rule Cache  │          │ Rule Cache  │ │ Rule Cache  │          │ Rule Cache  │
   │ RL Middleware│         │ RL Middleware││ RL Middleware│         │ RL Middleware│
   └──────┬──────┘          └──────┬──────┘ └──────┬──────┘          └──────┬──────┘
          └────────────────────────┼───────────────┼────────────────────────┘
                                   ▼
                         ┌─────────────────────┐
                         │    Redis Cluster    │
                         │ Atomic Token Bucket │
                         │ Shared RL State     │
                         └──────────┬──────────┘
                                    ▼
                              API Services
                                    │
                                    ▼
                         Downstream Dependencies
```

------------------------------------------------------------------------

# 13. Request Flow

1.  Client sends request.
2.  Load balancer selects a gateway.
3.  Gateway authenticates/extracts identity.
4.  Gateway obtains applicable rule from local rule cache.
5.  Gateway builds rate-limit key.
6.  Gateway executes one atomic operation against Redis.
7.  Redis refills bucket based on elapsed time.
8.  Redis caps tokens at capacity.
9.  Redis checks availability.
10. If available, consumes token.
11. Returns allow/reject decision.
12. Gateway forwards request or returns HTTP 429.

``` text
Request
   │
   ▼
Gateway
   │
   ├── Identify user/IP/API key
   │
   ├── Local rule cache
   │
   ├── Build key
   │
   ▼
Redis Atomic Operation
   │
   ├── Refill
   ├── Cap
   ├── Check
   └── Consume
   │
 ┌─┴───────┐
 ▼         ▼
ALLOW     REJECT
 │         │
 ▼         ▼
Backend   429 + Retry Info
```

------------------------------------------------------------------------

# 14. APIs / Interfaces / Events

The limiter does not necessarily need a public REST API.

At the gateway it may be middleware:

``` text
checkRateLimit(identity, resource, rule)
```

Conceptual response:

``` json
{
  "allowed": true,
  "remaining": 4,
  "retryAfter": null
}
```

Rejected:

``` json
{
  "allowed": false,
  "remaining": 0,
  "retryAfter": 5
}
```

A separate internal HTTP rate-limiter service adds a network hop:

``` text
Gateway → HTTP → Rate Limiter Service
```

For our design:

``` text
Gateway Middleware → Redis Atomic Operation
```

is preferred for the hot path.

------------------------------------------------------------------------

# 15. Data Model

## 15.1 Token Bucket State

Key:

``` text
rate_limit:user:user123:POST:/payment
```

State:

``` text
tokensRemaining
lastRefillTimestamp
```

Rule configuration:

``` text
ruleId
identityType
resourcePattern
algorithm
capacity
refillRate
failureMode
```

Example:

``` text
ruleId       = payment-user-limit
algorithm    = TOKEN_BUCKET
capacity     = 10
refillRate   = 1 token/sec
failureMode  = FAIL_CLOSED
```

------------------------------------------------------------------------

# 16. TTL

If a user stops sending requests, do not keep state forever.

``` text
User active
    ↓
Redis bucket exists
    ↓
User inactive for long time
    ↓
TTL expires
    ↓
Memory released
```

TTL should generally be long enough for the bucket to become fully
refilled, plus implementation-specific safety buffer.

When state no longer exists:

``` text
New request
   ↓
Treat bucket as initially full
```

------------------------------------------------------------------------

# 17. Token Bucket Deep Dive

Suppose:

``` text
Capacity = 10
Refill Rate = 2 tokens/sec
```

Stored state:

``` text
tokens = 3
lastRefill = T1
```

Request arrives at `T2`.

## Step 1 --- Elapsed Time

``` text
elapsed = T2 - T1
```

Suppose:

``` text
elapsed = 2 seconds
```

## Step 2 --- Refill

``` text
tokensAdded = elapsed × refillRate
            = 2 × 2
            = 4
```

## Step 3 --- Cap at Capacity

``` text
availableTokens =
min(capacity, oldTokens + tokensAdded)
```

``` text
min(10, 3 + 4) = 7
```

## Step 4 --- Check

If:

``` text
availableTokens >= 1
```

then:

``` text
availableTokens--
ALLOW
```

Otherwise:

``` text
REJECT
```

------------------------------------------------------------------------

# 18. Consistency and Concurrency

Suppose:

``` text
Remaining tokens = 1
```

Two gateways process requests simultaneously.

``` text
Gateway #1                 Gateway #2
    │                           │
Read = 1                    Read = 1
    │                           │
Token exists                Token exists
    │                           │
ALLOW ❌                    ALLOW ❌
```

We allowed 2 requests using 1 token.

This is a race condition.

------------------------------------------------------------------------

## Bad Approach --- Application Read Then Write

``` text
GET
 ↓
Application checks
 ↓
SET
```

### Bad because

-   Multiple network round trips
-   Race window between read and update
-   Not distributed-safe

------------------------------------------------------------------------

## Could We Use Application-Level `synchronized`?

No.

``` text
Gateway #1 JVM → synchronized lock A
Gateway #2 JVM → synchronized lock B
Gateway #3 JVM → synchronized lock C
```

A Java local lock only coordinates threads inside one JVM/process.

It does not coordinate multiple application instances.

------------------------------------------------------------------------

## Could We Use a Distributed Lock?

``` text
Acquire distributed lock
        ↓
Read state
        ↓
Check
        ↓
Update
        ↓
Release
```

### Good

Provides mutual exclusion.

### Bad

For a high-QPS hot path:

-   Lock contention
-   Extra coordination
-   Extra latency
-   Lock expiry/failure complexity
-   Requests may wait

### Decision

Avoid explicit locking if the datastore can perform the complete state
transition atomically.

------------------------------------------------------------------------

## What About Optimistic/Pessimistic Locking?

These are useful concurrency techniques, especially with relational
databases.

### Optimistic locking

Good: - Detects concurrent updates without holding locks

Bad here: - Failed updates may require retries - More database round
trips - High contention can cause repeated conflicts - Database remains
on hot path

### Pessimistic locking

Good: - Strong mutual exclusion

Bad here: - Lock waits and contention - Transaction overhead - Poorer
throughput under hot keys - Higher latency

### Key Interview Conclusion

> We are not saying these techniques are incorrect. We are rejecting
> them because our selected problem constraints are a very high-QPS,
> low-latency hot path, and Redis gives us an atomic state transition
> without putting a relational database transaction and lock/retry
> mechanism on every request.

------------------------------------------------------------------------

# 19. Final Concurrency Decision --- Atomic Redis Operation

The entire operation must be logically atomic:

``` text
Refill
  +
Check
  +
Consume
  +
Update
```

``` text
Gateway
   │
   │ One atomic execution
   ▼
┌──────────────────────────┐
│          Redis           │
│                          │
│ Read state               │
│ Calculate refill         │
│ Check availability       │
│ Consume if allowed       │
│ Update state             │
│                          │
│       ALL ATOMIC         │
└──────────────────────────┘
```

A Redis-side Lua script is a common implementation.

The key concept:

> **Do not split check-and-update into independently competing
> operations.**

------------------------------------------------------------------------

# 20. Configuration and Rule Caching

Rules change much less frequently than requests.

## Bad Design

``` text
Every Request
    ↓
Gateway
    ↓
Config Database
    ↓
Redis
```

Problems:

-   Extra latency
-   Config DB bottleneck
-   Unnecessary network traffic

## Better Design

``` text
Config Service
      │
 Push / Poll / Event
      ▼
Gateway Local Rule Cache
```

Request path:

``` text
Request
   ↓
Local Rule Cache
   ↓
Redis Atomic Check
```

### Decision

-   Cache **configuration locally**
-   Keep **distributed bucket state authoritative in Redis**

------------------------------------------------------------------------

# 21. Dynamic Configuration

Avoid:

``` text
Hardcoded rule
    ↓
Code change
    ↓
Redeploy
```

Use:

``` text
Admin/Config System
        │
        ▼
Configuration Store
        │
        ├── Polling
        ├── Webhook/Push
        └── Kafka/Message Queue
```

## Polling

Good: - Simple

Bad: - Update delay - Continuous requests

## Webhook/Push

Good: - Faster propagation - Efficient

Bad: - Delivery/retry complexity

## Kafka/Message Queue

Good: - Decoupled - Event-driven - Scalable

Bad: - More infrastructure - Eventual consistency - More complexity

### Decision

Start simple. Use event-driven propagation when scale and fast dynamic
updates justify it.

------------------------------------------------------------------------

# 22. Scaling the Gateway Layer

Gateways should remain stateless regarding authoritative bucket state.

``` text
                  Load Balancer
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
      Gateway #1    Gateway #2    Gateway #N
          │             │             │
          └─────────────┼─────────────┘
                        ▼
                  Redis Cluster
```

More traffic:

``` text
Add more gateway instances
```

No user bucket state must move between gateway instances.

------------------------------------------------------------------------

# 23. Redis Scaling --- Sharding

A single Redis node may eventually become insufficient.

``` text
All Gateways
      │
      ▼
  One Redis 🔥
```

Scale with a cluster:

``` text
              Redis Cluster
        ┌─────────┼─────────┐
        ▼         ▼         ▼
      Shard 1   Shard 2   Shard 3
```

Keys are distributed by hash:

``` text
hash(rateLimitKey)
```

### Benefits

-   Distributes storage
-   Distributes writes
-   Distributes key load

------------------------------------------------------------------------

# 24. Hot Key Problem

Redis sharding solves **many keys**.

It does not automatically solve **one extremely hot key**.

``` text
Gateway #1 ──┐
Gateway #2 ──┤
Gateway #3 ──┼──► global:payment-limit 🔥
Gateway #N ──┘
```

One key belongs to one shard.

Possible strategies:

-   Hierarchical quotas
-   Partition global quota
-   Regional allocation
-   Approximate distributed counters
-   Multiple sub-quotas

### Trade-off

Strict single global counter gives stronger correctness but creates
coordination/hot-key pressure.

Partitioned quotas improve scalability but may allow bounded overshoot
or require quota allocation.

------------------------------------------------------------------------

# 25. Multi-Region Design

Bad for latency:

``` text
India Gateway
      │
      │ Long network trip
      ▼
US Redis
```

Better:

``` text
                 Global Routing
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
     Region A       Region B       Region C
        │              │              │
     Gateway        Gateway        Gateway
        │              │              │
      Redis A        Redis B        Redis C
```

### Good

-   Lower latency
-   Regional fault isolation

### Bad

If one identity uses multiple regions:

``` text
Region A quota + Region B quota
```

can exceed a strict global quota.

### Trade-off

``` text
Strict Global Limit
        vs
Low Regional Latency + Availability
```

Choose based on requirement.

------------------------------------------------------------------------

# 26. Redis Availability

Redis can become a dependency.

Use replication/failover.

``` text
          Primary
             │
       Replication
       ┌─────┴─────┐
       ▼           ▼
   Replica 1    Replica 2
```

On failure:

``` text
Primary down → Failover
```

------------------------------------------------------------------------

## Synchronous vs Asynchronous Replication

### Synchronous

Good: - Better consistency

Bad: - Higher latency - Reduced availability when replicas are unhealthy

### Asynchronous

Good: - Lower latency - Better write availability

Bad: - Replication lag - Possible stale/lost recent state after failover

### Decision

Depends on enforcement strictness.

For many rate-limit use cases, perfect consistency may be less important
than availability and latency, but this must be explicitly justified.

------------------------------------------------------------------------

# 27. Fail Open vs Fail Closed

Suppose Redis is unavailable.

There is no universal answer.

## Fail Closed

``` text
Redis down
    ↓
Reject request
```

### Good

-   Strong backend protection
-   Rate limiting is not silently disabled

### Bad

-   Infrastructure outage can reject legitimate traffic

## Fail Open

``` text
Redis down
    ↓
Allow request
```

### Good

-   Application remains available

### Bad

-   Rate limiting effectively disabled
-   Abuse may reach backend

### Final Decision

Make failure mode configurable per rule.

Example:

``` text
Login API                    → FAIL_CLOSED
Sensitive downstream quota   → FAIL_CLOSED
Normal read API              → FAIL_OPEN may be acceptable
```

------------------------------------------------------------------------

# 28. Timeouts and Retries

## Timeouts

Never wait indefinitely.

Bad:

``` text
Gateway → Wait for Redis forever
```

Better:

``` text
Short timeout
      ↓
Apply failure policy
      ↓
Fail-open or fail-closed
```

## Retries

Blind retries can amplify overload.

``` text
Redis slow
   ↓
Retry
   ↓
Retry
   ↓
Retry
   ↓
More Redis load ❌
```

For the synchronous decision path, prefer:

``` text
Fast timeout
+ Minimal/bounded retries
+ Explicit degradation policy
```

------------------------------------------------------------------------

# 29. Read Replicas --- When Appropriate

If we add informational reads such as:

``` text
Current limit
Remaining quota
```

read replicas can help scale those reads.

But:

``` text
Primary = latest state
Replica = potentially stale state
```

Therefore, do not use stale replicas for the authoritative allow/reject
decision unless the design explicitly tolerates that inconsistency.

------------------------------------------------------------------------

# 30. Security and Abuse Prevention

## Do Not Blindly Trust Client IP Headers

An attacker can send fake forwarding headers.

Trust forwarding information only from known trusted proxies/load
balancers.

## Prefer Authenticated Identity

IP limits can unfairly affect users behind NAT/shared networks.

Use:

``` text
IP for unauthenticated protection
User/API key after authentication
Endpoint-specific rules for sensitive APIs
```

## DDoS Is Layered

Application-level rate limiting alone cannot stop traffic that already
saturates the network.

``` text
Internet
   ↓
Edge/CDN/DDoS Protection
   ↓
Load Balancer
   ↓
Gateway Rate Limiter
   ↓
Application
```

------------------------------------------------------------------------

# 31. Observability

Important metrics:

## Traffic

-   Total requests/sec
-   Allowed/sec
-   Rejected/sec
-   429 percentage

## Performance

-   Rate-limit decision latency
-   Redis latency
-   Redis errors
-   Timeout rate

## Capacity

-   Redis CPU
-   Redis memory
-   Operations/sec
-   Network usage

## Hot Keys

Track most frequently accessed keys.

Useful for detecting:

-   Global hot keys
-   Popular tenants
-   Abusive users
-   Misconfigured rules

## Logs and Tracing

``` text
Request
   │
Rate Limiter
   ├── Metrics
   ├── Structured Logs
   └── Distributed Tracing
```

Example alerts:

-   Redis latency suddenly high
-   429 rate suddenly spikes
-   Rate limiter error rate increases
-   One key receives abnormal traffic

------------------------------------------------------------------------

# 32. Important Trade-offs

## Trade-off 1 --- Accuracy vs Memory

``` text
Sliding Window Log
High accuracy
      ↓
Store many timestamps
      ↓
High memory
```

``` text
Token Bucket
Small state
      ↓
Low memory
```

Decision: Token Bucket because our requirements prioritize controlled
bursts and efficient state.

------------------------------------------------------------------------

## Trade-off 2 --- Local Latency vs Distributed Correctness

``` text
Local State
Very fast
No network
BUT inconsistent across instances
```

``` text
Redis
Shared authoritative state
BUT network dependency
```

Decision: Redis for authoritative distributed enforcement.

------------------------------------------------------------------------

## Trade-off 3 --- Optimistic/Pessimistic Locking vs Hot-Path Latency

``` text
Database locking
Strong concurrency control
BUT transactions/locks/retries/database latency
```

``` text
Redis atomic operation
Shared state transition in one atomic execution
BUT Redis-specific implementation/dependency
```

Decision: Redis atomic operation for the high-QPS request path.

------------------------------------------------------------------------

## Trade-off 4 --- Fail Open vs Fail Closed

``` text
Fail Open
Higher availability
Lower protection
```

``` text
Fail Closed
Higher protection
Lower availability
```

Decision: configurable by endpoint/rule.

------------------------------------------------------------------------

## Trade-off 5 --- Bucket Capacity vs Burst Size

Large capacity:

Good: - Handles legitimate bursts

Bad: - Larger instantaneous load on backend

Small capacity:

Good: - Better protection

Bad: - Can reject legitimate bursty clients

------------------------------------------------------------------------

## Trade-off 6 --- Refill Rate vs User Experience

Higher refill:

Good: - Faster recovery for user

Bad: - Higher sustained backend load

Lower refill:

Good: - Stronger backend protection

Bad: - Longer wait for user

------------------------------------------------------------------------

## Trade-off 7 --- Strict Global Limit vs Regional Latency

``` text
Strict global state
Good: stronger enforcement
Bad: cross-region coordination
```

``` text
Regional quotas
Good: low latency/fault isolation
Bad: possible bounded global overshoot
```

------------------------------------------------------------------------

## Trade-off 8 --- Redis Cluster vs Hot Key

Sharding helps:

``` text
User1 → Shard1
User2 → Shard2
User3 → Shard3
```

But not:

``` text
All traffic → ONE global key 🔥
```

Use quota partitioning/hierarchy/approximation where justified.

------------------------------------------------------------------------

# 33. Complete Reasoning Chain

``` text
Need distributed enforcement
        ↓
Local state is inconsistent
        ↓
Need shared state
        ↓
Compare DB vs distributed in-memory store
        ↓
DB supports optimistic/pessimistic locking
but locking/transactions/retries are expensive at high-QPS hot path
        ↓
Redis selected for low latency + shared state
        ↓
Need controlled bursts
        ↓
Compare algorithms
        ↓
Token Bucket selected
        ↓
Multiple gateways update same bucket
        ↓
Race condition possible
        ↓
Application synchronized lock is not distributed
        ↓
Distributed lock adds contention/latency
        ↓
Need atomic state transition
        ↓
Redis-side atomic execution
        ↓
Rules change infrequently
        ↓
Do not query config DB on every request
        ↓
Local rule cache
        ↓
Traffic increases
        ↓
Scale gateways horizontally
        ↓
Redis load increases
        ↓
Cluster/shard by key
        ↓
Hot key may still exist
        ↓
Use hierarchical/partitioned quotas if needed
        ↓
Redis can fail
        ↓
Replication + failover
        ↓
Choose fail-open/fail-closed by rule
        ↓
Need safe operation
        ↓
Metrics + logs + tracing + alerts
```

------------------------------------------------------------------------

# 34. Final Interview Answer

> I would first clarify who is being rate limited, what resource is
> being limited, whether bursts are allowed, and how strict the accuracy
> requirement is. For our assumed requirements, we need distributed
> enforcement, low latency, configurable per-user/per-IP/per-endpoint
> policies, and controlled bursts.
>
> I would place enforcement at the API Gateway or middleware layer so
> excessive traffic is rejected before consuming backend resources.
> Because multiple gateway instances process requests, local counters
> are not sufficient for authoritative distributed enforcement.
>
> I would compare a traditional database, local memory, and a
> distributed in-memory store. A relational database can provide
> concurrency control through transactions and optimistic or pessimistic
> locking, but for a high-QPS hot path it adds read/write, transaction,
> lock, and potentially retry overhead. Therefore, I would keep
> configuration in a database but use Redis as the shared request-time
> state store.
>
> I would compare Fixed Window, Sliding Window Log, Sliding Window
> Counter, Token Bucket, and Leaky Bucket. Since our requirements allow
> controlled bursts while requiring low memory and high throughput, I
> would choose Token Bucket.
>
> Each gateway builds a key based on the applicable rule, identity, and
> resource. Redis stores the remaining tokens and last refill timestamp.
> Refill, check, consume, and update must happen atomically because
> multiple gateway instances can concurrently process requests for the
> same key. I would use a Redis-side atomic operation, such as Lua
> scripting, rather than application read-check-write, local
> synchronized locking, distributed locks, or database locking.
>
> Rules would be cached locally at gateways because configuration
> changes much less frequently than requests, while Redis remains
> authoritative for bucket state. Gateways scale horizontally, and Redis
> scales through clustering and sharding, with special handling for hot
> keys and global quotas.
>
> For failures, I would use Redis replication/failover and make
> fail-open versus fail-closed configurable by rule. Finally, I would
> monitor allowed/rejected traffic, 429 rate, decision latency, Redis
> latency/errors, timeouts, capacity, and hot keys.

------------------------------------------------------------------------

# 35. One-Line Interview Flow to Remember

``` text
Clarify
↓
Scope
↓
Functional + Non-Functional Requirements
↓
Estimate RPS / active keys / memory / hot keys
↓
Define rate-limit key
↓
Placement alternatives
↓
Choose Gateway/Middleware
↓
State-store alternatives
↓
Discuss DB + optimistic/pessimistic locking trade-off
↓
Reject DB hot-path overhead
↓
Choose Redis
↓
Algorithm alternatives
↓
Choose Token Bucket
↓
Design key/state/TTL
↓
Identify distributed race condition
↓
Reject local locks / explicit distributed locks where unnecessary
↓
Atomic Redis operation
↓
Cache configuration locally
↓
Scale gateways
↓
Shard Redis
↓
Handle hot keys
↓
Replication/failover
↓
Fail-open vs fail-closed
↓
Multi-region trade-off
↓
Security
↓
Observability
↓
Final architecture
```

------------------------------------------------------------------------

# 36. The Most Important Mental Model

For **every design decision**, use:

``` text
Requirement
    ↓
What problem does this create?
    ↓
What options do we have?
    ↓
Why is each option good?
    ↓
Why is each option bad?
    ↓
Which trade-off best matches our requirements?
    ↓
Make the decision
    ↓
What new problem does that decision create?
    ↓
Repeat
```

## Final Principle

> **Do not memorize the final architecture. Memorize the reasoning that
> leads to it.**
>
> A strong HLD answer evolves naturally:
>
> **Requirement → Problem → Alternatives → Trade-offs → Decision → Next
> Problem**
