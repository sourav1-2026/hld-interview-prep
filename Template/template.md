# HLD Interview Design Template

A reusable framework to answer **almost any System Design / HLD interview question**.

The main principle:

> **Do not start with technologies. Start with requirements, scope, scale, and constraints. Then let those constraints drive the architecture.**

---

# 1. HLD Interview Flow

Use this sequence in almost every interview:

```text
1. Clarify Requirements
        ↓
2. Define Scope
        ↓
3. Define Non-Functional Requirements
        ↓
4. Back-of-the-Envelope Estimation
        ↓
5. Define APIs / Events
        ↓
6. High-Level Architecture
        ↓
7. Data Model
        ↓
8. Deep Dive into Critical Components
        ↓
9. Scaling
        ↓
10. Reliability / Fault Tolerance
        ↓
11. Consistency / Concurrency
        ↓
12. Caching
        ↓
13. Security
        ↓
14. Observability
        ↓
15. Bottlenecks + Trade-offs
```

You don't have to spend equal time on every section.

> **Spend the most time on the difficult part of the particular system.**

For example:

| System              | Main Deep-Dive Area              |
| ------------------- | -------------------------------- |
| URL Shortener       | ID generation, DB scaling        |
| Instagram           | Feed generation, fan-out         |
| Uber                | Location + matching              |
| Ticket Booking      | Concurrency + consistency        |
| WhatsApp            | Message delivery                 |
| Netflix             | Video delivery + CDN             |
| YouTube             | Video upload + transcoding + CDN |
| Notification System | Queues + fan-out + retries       |

---

# 2. Step 1 — Clarify Requirements

Before designing anything, understand **what exactly needs to be built**.

## Functional Requirements

Ask:

* What can the user do?
* What are the core operations?
* What is explicitly required?
* What is not required?

Example — Design a Food Delivery System:

```text
Functional Requirements:

1. User can search restaurants.
2. User can view menu.
3. User can place an order.
4. Restaurant can accept/reject order.
5. Delivery partner can accept delivery.
6. User can track order.
```

Then narrow the scope:

> "For this design, I'll focus mainly on order placement, restaurant assignment, and delivery tracking."

---

# 3. How to Think About Scope

This is one of the most important HLD skills.

A system can become **infinitely large** if you try to design everything.

For example:

## Question

> "Design Amazon."

You could potentially discuss:

```text
User Management
Product Catalog
Search
Recommendations
Cart
Orders
Payments
Inventory
Shipping
Reviews
Notifications
Seller Platform
Analytics
Fraud Detection
...
```

This is impossible to deeply design in one interview.

Instead, identify the **core user journey**.

For example:

```text
Browse Product
      ↓
Add to Cart
      ↓
Place Order
      ↓
Payment
      ↓
Inventory
      ↓
Order Confirmation
```

Then say:

> "There are many subsystems in Amazon. For this interview, I'll focus on the core purchase flow: product selection → cart → order → payment → inventory. I'll treat search, recommendation, and seller systems as external systems."

### A practical scope formula

Think:

```text
Scope = Core User Journey + Important Business Rules
```

Not:

```text
Scope = Everything the real company does
```

### How to decide what belongs in scope?

Ask yourself:

### A. Is it directly required by the question?

If yes → probably in scope.

### B. Is it necessary for the core workflow?

If yes → include it.

### C. Is it an independent subsystem?

If yes → mention it but don't deep dive unless asked.

### D. Does it significantly affect architecture?

If yes → discuss it.

---

## Example: Design YouTube

Don't attempt:

```text
YouTube
├── Video
├── Search
├── Recommendation
├── Ads
├── Comments
├── Likes
├── Subscriptions
├── Live Streaming
├── Shorts
└── Creator Analytics
```

Instead:

```text
Core scope:

Upload Video
     ↓
Process Video
     ↓
Store Video
     ↓
Serve Video
     ↓
Stream to User
```

Then explicitly say:

> "I'll focus on video upload, processing, storage and streaming. Recommendation, advertisements, comments and live streaming are outside the scope."

This demonstrates **scope control**.

---

# 4. Step 2 — Non-Functional Requirements

Now identify the system qualities.

Typical NFRs:

```text
Availability
Scalability
Latency
Consistency
Durability
Reliability
Security
Throughput
```

Don't blindly optimize everything.

Ask:

> "Which property is more important for this system?"

For example:

### Banking Transaction

Consistency is extremely important.

```text
Consistency > Availability
```

### Social Media Feed

Slightly stale data may be acceptable.

```text
Availability + Latency > Strong Consistency
```

### Payment System

```text
Correctness
+
Consistency
+
Durability
```

are critical.

---

# 5. Step 3 — Back-of-the-Envelope Estimation

The goal is **not mathematical precision**.

The goal is:

> Convert vague requirements into approximate engineering numbers.

Usually estimate:

```text
Users
DAU / MAU
Requests/day
QPS
Peak QPS
Read/Write ratio
Storage
Bandwidth
```

---

## Example

Suppose:

```text
100M registered users
10M DAU

Each user performs 20 requests/day
```

Then:

```text
Requests/day

= 10M × 20
= 200M requests/day
```

Convert to average QPS:

```text
QPS
= 200M / 86,400

≈ 2,315 requests/sec
```

For a rough interview estimate, you can say:

```text
Average QPS ≈ 2.3K
```

Now estimate peak traffic.

Suppose peak traffic is approximately 5× average:

```text
Peak QPS
≈ 2.3K × 5
≈ 11.5K QPS
```

So your architecture should comfortably handle around:

```text
~12K peak requests/sec
```

---

# 6. How to Actually Think About Estimation

Use this mental chain:

```text
Users
  ↓
Active Users
  ↓
Actions per User
  ↓
Total Actions / Day
  ↓
Average QPS
  ↓
Peak QPS
  ↓
Storage
  ↓
Bandwidth
```

---

## Storage Estimation

Suppose:

```text
100M messages/day

Each message ≈ 500 bytes
```

Then:

```text
Daily storage
= 100M × 500 bytes
= 50 GB/day
```

Approximately:

```text
1 year
≈ 50 GB × 365
≈ 18.25 TB
```

Then remember:

```text
Actual storage > raw data
```

because of:

```text
Indexes
Replication
Metadata
Backups
Overhead
```

If replication factor is 3:

```text
18.25 TB × 3
≈ 54.75 TB
```

So you can say:

> "Raw yearly storage is around 18 TB, and with replication and indexing the actual requirement will be significantly higher."

---

# 7. Important Estimation Numbers to Remember

You don't need hundreds of formulas.

Remember:

```text
1 day = 86,400 seconds

1M requests/day
≈ 12 QPS

100M requests/day

≈ 1,157 QPS

1B requests/day
≈ 11,574 QPS
```

These are useful mental shortcuts.

Also remember:

```text
1 KB × 1M
≈ 1 GB
```

Approximately.

---

# 8. Step 4 — Define APIs

Define only the important APIs.

Example:

```http
POST /orders

GET /orders/{orderId}

POST /orders/{orderId}/cancel

GET /users/{userId}/orders
```

For each important API think about:

```text
Request
Response
Idempotency
Authentication
Latency
Errors
```

For operations such as payment/order creation, always think about:

> **What happens if the client retries the request?**

This naturally leads to **idempotency**.

---

# 9. Step 5 — High-Level Architecture

Now draw the basic system.

Start simple.

```text
                Client
                   |
                   ↓
             Load Balancer
                   |
                   ↓
              API Gateway
                   |
          ┌────────┼────────┐
          ↓        ↓        ↓
       User     Order    Payment
      Service   Service   Service
          |        |        |
          ↓        ↓        ↓
        DB       DB       DB
```

Then add infrastructure only when required:

```text
Redis
Kafka
CDN
Object Storage
Search
Read Replicas
Sharding
```

---

# 10. Step 6 — Data Model

Identify the major entities.

Example:

```text
User
 ├── user_id
 ├── name
 └── email

Order
 ├── order_id
 ├── user_id
 ├── status
 ├── amount
 └── created_at

OrderItem
 ├── order_id
 ├── product_id
 └── quantity
```

Then discuss:

```text
SQL vs NoSQL
Indexes
Partitioning
Replication
Sharding
Data retention
```

---

# 11. Step 7 — Deep Dive

Ask:

> **What is the hardest part of this system?**

This should become the main discussion.

Example:

### Ticket Booking

```text
Two users
     |
     ↓
Same Seat
     |
     ↓
Concurrency Problem
     |
     ↓
Need Atomic Reservation
```

Discuss:

```text
Optimistic Locking
Pessimistic Locking
Atomic DB Update
Distributed Lock
Reservation Timeout
```

Don't just say:

> "Use Redis lock."

Explain **why** you need it and what happens when Redis fails.

---

# 12. Step 8 — Scaling

When the interviewer asks:

> "How will you scale this?"

Don't randomly list technologies.

Systematically walk through each layer.

## Scaling Checklist

```text
1. Application Layer
2. Database Layer
3. Cache Layer
4. Asynchronous Processing
5. Read/Write Traffic
6. Static Content
7. Hotspots
8. Data Partitioning
```

---

## 12.1 Application Scaling

Ask:

> "Can my service instances be stateless?"

If yes:

```text
                 Load Balancer
                /      |      \
               ↓       ↓       ↓
            Server   Server   Server
```

Then horizontally scale:

```text
1 instance
   ↓
10 instances
   ↓
100 instances
```

Use:

```text
Load Balancer
Auto Scaling
Stateless Services
Connection Pooling
```

Avoid storing session state locally.

---

# 13. Database Scaling

If the DB becomes the bottleneck:

### First

Optimize:

```text
Indexes
Queries
Connection Pool
Schema
```

### Then

Use read replicas:

```text
                 DB
                  |
          ┌───────┴────────┐
          ↓                ↓
       Primary          Replica
       (Write)            (Read)
```

### Then

Partition large datasets:

```text
Orders
  |
  ├── Partition 2025
  ├── Partition 2026
  └── Partition 2027
```

### Finally

If one database node cannot handle the workload:

```text
             Sharding
                |
      ┌─────────┼─────────┐
      ↓         ↓         ↓
   Shard 1   Shard 2   Shard 3
```

The important idea:

> **Scale in increasing complexity.**

Don't jump directly to sharding.

---

# 14. Cache Scaling

Ask:

> "What data is read frequently but changes relatively less frequently?"

Potential candidates:

```text
User Profile
Product Details
Configuration
Popular Content
Session Data
```

Typical flow:

```text
Client
  ↓
Service
  ↓
Redis
  ↓ cache miss
Database
```

Then think about:

```text
Cache Hit Ratio
TTL
Eviction
Cache Invalidation
Cache Stampede
Hot Keys
Redis Failure
```

---

# 15. Asynchronous Scaling

If some work doesn't need to happen synchronously:

```text
Client
  ↓
API
  ↓
Kafka
  ↓
Consumers
  ↓
Processing
```

Useful for:

```text
Notifications
Emails
Analytics
Audit Logs
Search Indexing
Report Generation
Video Processing
```

Benefits:

```text
Decoupling
Traffic Smoothing
Independent Scaling
Better Latency
Retryability
```

---

# 16. Read vs Write Scaling

Always ask:

> "Is this system read-heavy or write-heavy?"

### Read-heavy

Use:

```text
Cache
Read Replicas
CDN
Denormalization
Search Index
```

### Write-heavy

Use:

```text
Partitioning
Sharding
Batching
Async Processing
Write-optimized DB
Queues
```

---

# 17. Hotspot Analysis

Even if the overall system scales, one particular key may become a bottleneck.

Examples:

```text
Celebrity user
Popular product
Popular video
Flash sale item
Single partition
```

Example:

```text
Product A
   ↓
10M requests
   ↓
Same DB partition
   ↓
Hot partition
```

Solutions may include:

```text
Caching
Key Replication
Request Distribution
Sharding
Read Replicas
Rate Limiting
```

---

# 18. Step 9 — Reliability

Now systematically ask:

> "What can fail?"

Go through:

```text
Application
Database
Cache
Message Broker
Network
Load Balancer
External Services
```

Then define:

```text
Timeout
Retry
Circuit Breaker
Failover
Replication
Health Check
Rate Limiting
Dead Letter Queue
```

---

# 19. Step 10 — Consistency

Ask:

> "Does every user need to see the latest value immediately?"

If yes:

```text
Strong Consistency
```

If not:

```text
Eventual Consistency
```

Example:

### Bank Balance

```text
Strong Consistency
```

### Instagram Like Count

```text
Eventual Consistency
```

The important part is explaining **why**.

---

# 20. Step 11 — Concurrency

Always identify race conditions.

Example:

```text
User A ─────┐
            ↓
          Seat A
            ↑
User B ─────┘
```

Both users cannot successfully book the same seat.

Possible solutions:

```text
Atomic DB operation
Optimistic locking
Pessimistic locking
Distributed lock
Queue
```

Also think about:

```text
Duplicate Requests
Retries
Idempotency
Race Conditions
```

---

# 21. Step 12 — Reliability vs Fault Tolerance

Keep this mental model:

```text
Fault
 ↓
Something goes wrong

Fault Detection
 ↓
Identify the problem

Fault Recovery
 ↓
Restore the system

Fault Tolerance
 ↓
System continues operating despite failure
```

Example:

```text
DB Primary fails
       ↓
Health check detects failure
       ↓
Replica promoted
       ↓
Traffic redirected
       ↓
System continues operating
```

---

# 22. Step 13 — Security

Briefly cover:

```text
Authentication
Authorization
Encryption
TLS
Input Validation
Rate Limiting
Secrets Management
PII Protection
Audit Logs
```

Don't spend 15 minutes here unless security is the core requirement.

---

# 23. Step 14 — Observability

Mention:

```text
Metrics
Logs
Tracing
Alerts
```

Important metrics:

```text
QPS
Latency
Error Rate
CPU
Memory
DB Connections
Cache Hit Ratio
Kafka Lag
Queue Depth
```

For distributed systems:

```text
Request
  ↓
Service A
  ↓
Service B
  ↓
Kafka
  ↓
Service C
```

Distributed tracing helps follow the complete request.

---

# 24. Step 15 — Bottlenecks and Trade-offs

Always finish with:

### Current bottleneck

```text
Database write capacity
```

### Why?

```text
All writes go to one primary.
```

### Solution

```text
Partition / Shard / Queue writes
```

### Trade-off

```text
More infrastructure
+
More operational complexity
+
Potential consistency challenges
```

This is extremely important.

A good HLD answer should not sound like:

> "My architecture solves everything."

Instead:

> "This design handles the current scale. If traffic grows by 10x, the database becomes the first bottleneck, and I would address it using partitioning/sharding."

---

# 25. Complete Interview Template

When the interviewer gives you a question, mentally use this:

```text
==================================================
HLD INTERVIEW TEMPLATE
==================================================

1. REQUIREMENTS
----------------
Functional:
- What should the system do?
- Who are the users?
- What are the core operations?

Non-functional:
- Availability?
- Latency?
- Consistency?
- Durability?
- Security?

Clarify assumptions.


2. SCOPE
--------
Identify the core user journey.

In scope:
- ...
- ...
- ...

Out of scope:
- ...
- ...

Focus on the most important workflow.


3. SCALE / ESTIMATION
---------------------
Users:
DAU:
Requests/user/day:
Read/write ratio:

Requests/day:
Average QPS:
Peak QPS:

Data size:
Daily storage:
Yearly storage:

Bandwidth:

Use approximate numbers.


4. APIs / EVENTS
----------------
Important APIs:

POST /...
GET  /...
PUT  /...

Important events:

OrderCreated
PaymentCompleted
...


5. HIGH-LEVEL ARCHITECTURE
--------------------------

Client
   ↓
Load Balancer / API Gateway
   ↓
Services
   ↓
Cache / Queue / DB
   ↓
External Systems


6. DATA MODEL
-------------
Main entities:
- User
- Order
- Product

DB choice:
SQL / NoSQL

Indexes:
...

Partition key:
...

Replication:
...


7. CRITICAL DEEP DIVE
---------------------
What is the hardest part?

Why is it difficult?

How will we solve it?

What happens during failure?

What are the trade-offs?


8. SCALING
----------
Application:
- Horizontal scaling
- Stateless services
- Load balancing

Database:
- Query optimization
- Indexes
- Read replicas
- Partitioning
- Sharding

Cache:
- Redis
- TTL
- Invalidation
- Hot keys

Async:
- Kafka / Queue
- Consumers
- Retry
- DLQ

Static:
- CDN
- Object Storage

Hotspots:
- Identify hot keys / partitions
- Distribute traffic


9. RELIABILITY
--------------
Failure scenarios:

Service failure
DB failure
Cache failure
Kafka failure
Network failure

Solutions:

Timeout
Retry
Circuit breaker
Replication
Failover
Health checks
DLQ


10. CONSISTENCY
---------------
What needs strong consistency?

What can be eventually consistent?

Why?


11. CONCURRENCY
--------------
Possible race conditions?

How do we guarantee correctness?

Options:
- Atomic operation
- Optimistic locking
- Pessimistic locking
- Distributed lock
- Queue


12. CACHING
-----------
What should be cached?

Cache strategy:
- Cache-aside
- TTL
- Invalidation

Failure:
- Cache miss
- Redis unavailable
- Stampede
- Hot key


13. SECURITY
------------
Authentication
Authorization
TLS
Encryption
Rate limiting
Input validation
Secrets
Audit


14. OBSERVABILITY
-----------------
Metrics
Logs
Tracing
Alerts

Important metrics:
- QPS
- Latency
- Error rate
- CPU
- DB connections
- Queue lag
- Cache hit ratio


15. BOTTLENECKS
--------------
What is the current bottleneck?

Why?

How will it scale?

What happens at 10x traffic?


16. TRADE-OFFS
--------------
What did we optimize for?

What did we sacrifice?

Example:

Availability + latency
vs
Strong consistency

Simplicity
vs
Scalability

Cost
vs
Performance
```

# 26. The Most Important Mental Model

Don't memorize 15 technologies.

Memorize these **questions**:

```text
                    HLD
                     |
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
     WHAT?          HOW?          WHAT IF?
       |             |             |
 Requirements    Architecture    Failure
 Scope           Data            Scale
 Scale           Components      Recovery
 APIs            Communication   Bottleneck
       |             |             |
       └─────────────┼─────────────┘
                     ↓
                 TRADE-OFFS
```

For every component, ask:

```text
Why do I need it?
What problem does it solve?
What happens if it fails?
How does it scale?
What trade-off does it introduce?
```

---

# 27. How to Speak During the Interview

A very good interview flow sounds like this:

### Start

> "Before jumping into the architecture, I'll clarify the functional and non-functional requirements."

### Scope

> "There are several possible components, but I'll focus on the core user journey and keep X and Y out of scope."

### Scale

> "Let me make a few assumptions about users and traffic so that we can make appropriate architectural decisions."

### Architecture

> "Based on these requirements and scale, here's the high-level architecture."

### Deep dive

> "The most challenging part here is X, so I'll dive deeper into that."

### Scaling

> "Now let's see what happens if traffic increases 10x. I'll go layer by layer: application, database, cache, asynchronous processing, and hotspots."

### Reliability

> "Let's walk through the major failure scenarios and see how the system recovers."

### Trade-offs

> "This design optimizes for X over Y because of the requirements we established earlier."

---

# 28. Golden Rule

The entire HLD interview can be reduced to this:

```text
Requirements
     ↓
Constraints
     ↓
Scale
     ↓
Architecture
     ↓
Bottleneck
     ↓
Scale the bottleneck
     ↓
Handle failures
     ↓
Discuss trade-offs
```

And remember:

> **Every technology should have a reason.**

Bad:

```text
Redis + Kafka + Kubernetes + Cassandra + Elasticsearch
```

Good:

```text
Redis
→ Reduce frequent reads from DB

Kafka
→ Decouple asynchronous processing

Read Replica
→ Scale read traffic

Partitioning
→ Handle large dataset

CDN
→ Reduce latency and origin traffic
```

That is the mindset you should use for **every HLD question**.
