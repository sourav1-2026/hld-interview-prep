# Ticketmaster-Like HLD — From Basic to Advanced

## 0. Mental Model

The goal is not to memorize technologies.

The design should grow as a story:

> **Problem → Why current design fails → Possible solutions → Trade-off → Better solution → Next problem**

A simplified Ticketmaster-like system has four major concerns:

1. **Discovery** — find events.
2. **Event details** — show event, venue, performers, seat-map information.
3. **Inventory / Booking** — safely reserve and book seats under concurrency.
4. **Payment** — complete payment reliably without holding database locks for a long time.

At very high traffic, two additional concerns appear:

5. **Virtual waiting room** — control how many users enter the booking path.
6. **Waitlist** — handle inventory that becomes available after sell-out.

---

# 1. Functional Requirements

## 1.1 Event Discovery

Users should be able to:

- Search by event name / artist / team.
- Filter by city.
- Filter by date.
- Filter by event type.
- Paginate results.
- Sort/rank results.

Example:

```text
GET /search?q=Coldplay&city=Mumbai
```

---

## 1.2 Event Details

Once the user selects an event:

```text
GET /events/E123
```

Return:

- Event information.
- Venue.
- Performer.
- Date/time.
- Seat-map structure.
- Ticket categories.

---

## 1.3 Seat Availability

Example:

```text
GET /events/E123/seats
```

The UI may display:

```text
A1 AVAILABLE
A2 AVAILABLE
A3 BOOKED
A4 RESERVED
```

Important:

> The seat map shown to the user is only a snapshot.

A seat that appears available can be taken by another user before the current user calls `reserve`.

Therefore:

```text
GET /seats
```

does **not** guarantee the seat.

The actual guarantee happens during:

```text
POST /reserve
```

---

## 1.4 Reservation

A user temporarily holds seats while completing checkout.

Example:

```text
A10 → RESERVED
A11 → RESERVED
```

with:

```text
expires_at = current_time + 5 minutes
```

---

## 1.5 Payment

The user pays through an external Payment Service Provider (PSP).

Example:

```text
Booking → Payment Provider → Payment Success
```

---

## 1.6 Booking

After successful payment:

```text
RESERVED → BOOKED
```

A booking represents the purchase/order.

A ticket represents an individual seat/ticket entitlement.

Example:

```text
Booking B123
 ├── Ticket A10
 ├── Ticket A11
 └── Ticket A12
```

The booking owns:

- Payment status.
- Overall booking status.
- Total amount.

---

## 1.7 Waitlist

If an event is sold out, users can join a waitlist.

When inventory becomes available because of:

- Cancellation.
- Refund.
- Expired reservation.
- Admin release.

the next eligible waitlisted user can receive an offer.

---

## 1.8 Virtual Waiting Room

For extremely popular events:

```text
10 million users
       ↓
Virtual Waiting Room
       ↓
Controlled number of users
       ↓
Booking system
```

The purpose is **admission control**, not seat reservation.

---

# 2. Non-Functional Requirements

Important NFRs:

- High availability.
- Low latency for reads.
- High throughput.
- Horizontal scalability.
- Strong correctness for inventory.
- No double booking.
- Reliable payment confirmation.
- Fault tolerance.
- Idempotency.
- Eventual consistency where acceptable.
- Protection against traffic spikes.

The most important distinction is:

> Search can tolerate eventual consistency. Booking cannot tolerate incorrect inventory.

---

# 3. Rough Capacity Thinking

Suppose:

```text
10M users
5K purchase-path concurrency
```

We should not allow all 10M users to directly hit the booking system.

Instead:

```text
10M users
   ↓
Waiting Room
   ↓
5K controlled users
   ↓
Booking System
```

This protects:

- Application servers.
- Database.
- Redis.
- Payment flow.

---

# 4. Start With the Simplest Architecture

Initially:

```text
Client
   ↓
Load Balancer
   ↓
Backend Service
   ↓
PostgreSQL
```

The backend can handle:

- Event APIs.
- Search.
- Seat availability.
- Booking.

This is a good starting point.

Do not introduce microservices, Elasticsearch, Redis, Kafka, etc. just because they are popular.

Introduce a technology only when a real problem appears.

---

# 5. Event Detail vs Search

At first we may have:

```text
Backend Service
   ↓
PostgreSQL
```

But two different use cases exist.

## Event Service

Question:

> "Tell me about event E123."

This is mostly:

```text
eventId → event details
```

Example:

```text
GET /events/E123
```

---

## Search Service

Question:

> "Find Coldplay events in Mumbai this month."

Now we need:

- Full-text search.
- Filtering.
- Ranking.
- Sorting.
- Pagination.
- Autocomplete.
- Fuzzy matching.

Example:

```text
GET /search?q=Coldplay&city=Mumbai
```

These are different workloads.

---

# 6. Why Not Keep Search and Event Details Together?

Technically we can.

Initially:

```text
Event Service
 ├── GET /events/{id}
 └── GET /search
```

But eventually workloads diverge.

Suppose:

```text
Search traffic = 100K requests/sec
Event detail = 10K requests/sec
```

If both are in the same service, a search spike may force us to scale the entire Event Service.

Instead:

```text
                 ┌── Event Service
Client → Gateway ┤
                 └── Search Service
```

Now:

```text
Search Service → 100 pods
Event Service  → 20 pods
```

They can scale independently.

### Interview Answer

> Search and event detail have different access patterns and scaling characteristics, so separating them allows independent scaling and optimization.

---

# 7. Why Normal SQL Search Can Become a Problem

Suppose we have millions of events.

A query such as:

```sql
SELECT *
FROM events
WHERE name LIKE '%Taylor%';
```

can become expensive.

The leading wildcard makes normal B-tree indexing less useful.

The database may need to inspect many rows.

As the dataset and search traffic increase:

```text
More rows
   ↓
More scanning
   ↓
More CPU / I/O
   ↓
Higher latency
```

However, structured filters can often be indexed efficiently:

```sql
city
date
event_type
performer_id
```

So PostgreSQL is still a perfectly reasonable starting point.

---

# 8. PostgreSQL Full-Text Search as an Intermediate Solution

Before introducing Elasticsearch, PostgreSQL full-text search can be considered.

Use it when:

- Dataset is moderate.
- Search requirements are simple.
- Search traffic is manageable.
- Ranking/fuzzy/autocomplete requirements are limited.

This avoids unnecessary infrastructure.

---

# 9. Why Elasticsearch / OpenSearch?

When search becomes a specialized workload, Elasticsearch/OpenSearch becomes useful.

It is optimized for:

- Full-text search.
- Fuzzy search.
- Autocomplete.
- Ranking.
- Filtering.
- Faceting.
- Large search workloads.

Architecture:

```text
                    ┌── PostgreSQL
                    │    Source of Truth
                    │
                    └── CDC / Events
                           ↓
                        Indexer
                           ↓
                    Elasticsearch
                           ↑
                           │
                     Search Service
```

---

# 10. Elasticsearch Is Not the Source of Truth

Important:

```text
PostgreSQL = Source of Truth
Elasticsearch = Search Index
```

Example:

```text
PostgreSQL:
Event E123 = AVAILABLE

Elasticsearch:
Event E123 indexed
```

The search index may temporarily lag behind PostgreSQL.

That is acceptable for discovery.

But we should **never rely on Elasticsearch to decide whether a seat can be booked**.

Final inventory validation must happen against the authoritative booking/inventory state.

---

# 11. Search Eventual Consistency

Suppose:

```text
Event created
     ↓
PostgreSQL updated
     ↓
CDC/Event
     ↓
Indexer
     ↓
Elasticsearch updated
```

There can be a small delay.

Therefore:

```text
Create event
     ↓
Immediately search
     ↓
May not appear for a short time
```

This is acceptable for search.

But:

```text
Reserve seat
```

requires current authoritative state.

### Rule

> Discovery can be eventually consistent; inventory correctness must be strongly controlled.

---

# 12. Search Results Should Be Lightweight

Search should return something like:

```json
{
  "eventId": "E123",
  "name": "Coldplay",
  "city": "Mumbai",
  "date": "2026-10-20"
}
```

Do not return a massive seat map for every search result.

After selecting the event:

```text
GET /events/E123
```

Then:

```text
GET /events/E123/seats
```

This keeps search responses small.

---

# 13. Read-Heavy Event Page

Ticketing systems are usually read-heavy.

Many users:

- Search.
- Open event pages.
- Refresh.
- View venue information.
- View seat maps.

Far fewer users successfully complete purchases.

Therefore caching is useful.

```text
Client
   ↓
Event Service
   ↓
Redis
   ↓
PostgreSQL
```

For static information, CDN caching may also help.

Good cache candidates:

- Event metadata.
- Venue metadata.
- Performer information.
- Seat-map structure.

Be careful with:

- Current seat availability.
- Booking state.

These are highly volatile.

---

# 14. The First Major Problem: Double Booking

Suppose:

```text
Seat A10 = AVAILABLE
```

Two users arrive at almost the same time.

```text
User A → check A10 → available
User B → check A10 → available
```

Both may attempt:

```text
A10 → BOOKED
```

Without concurrency control:

```text
User A → SUCCESS
User B → SUCCESS
```

Now one seat has two bookings.

This is unacceptable.

---

# 15. Database Contention

When many transactions compete for the same database resource, we have **contention**.

Resources can include:

- Row.
- Table.
- Index.
- Memory.
- Hot counter.
- Connection pool.

Example:

```text
10,000 requests
      ↓
same seat row
      ↓
same DB resource
      ↓
contention
      ↓
waiting / timeouts / deadlocks
```

---

# 16. Approach 1 — Database Row Lock

One option:

```sql
BEGIN;

SELECT *
FROM seats
WHERE seat_id = 'A10'
FOR UPDATE;
```

Then:

```text
If available:
    update seat
Else:
    reject
```

Finally:

```sql
COMMIT;
```

`FOR UPDATE` locks the row.

Suppose:

```text
User A → locks A10
User B → waits
User C → waits
```

Only one transaction can modify the row at a time.

---

# 17. Why Holding DB Lock During Payment Is Bad

A naive design might be:

```text
BEGIN
   ↓
SELECT seat FOR UPDATE
   ↓
User pays
   ↓
Payment provider
   ↓
COMMIT
```

The problem is that payment can take seconds or longer.

The DB transaction and connection remain occupied.

Example:

```text
DB connection pool = 100
100 users are paying
        ↓
100 connections occupied
        ↓
User 101 arrives
        ↓
waits for DB connection
```

Now the booking system itself becomes a bottleneck.

---

# 18. lock_timeout Does Not Solve the Fundamental Problem

We can configure:

```text
lock_timeout = 2 seconds
```

Then waiting requests may fail after 2 seconds.

This prevents indefinite waiting, but:

> It converts contention into errors; it does not create a scalable booking flow.

Users may see:

```text
Unable to reserve seat
```

even though the system could have handled the request with a better reservation model.

---

# 19. External Payment Cannot Be Part of a DB Transaction

Database transaction:

```text
BEGIN
   ↓
DB changes
   ↓
COMMIT / ROLLBACK
```

Payment provider:

```text
External system
```

We cannot normally make both participate in one atomic transaction.

Example:

```text
DB: seat locked
   ↓
PSP: payment succeeds
   ↓
Network response is lost
```

Now the backend does not know whether payment succeeded.

If we rollback:

```text
Seat becomes available
BUT
User may have paid
```

If we commit:

```text
Seat remains booked
BUT
Payment status may be uncertain
```

Therefore we need a different design.

---

# 20. Better Solution — Business Reservation

Separate:

> **Technical DB lock**

from:

> **Business reservation**

Instead of holding a DB lock for minutes, change the business state:

```text
AVAILABLE
    ↓
RESERVED
    ↓
BOOKED
```

Example:

```text
A10 = RESERVED
reserved_by = U123
expires_at = 10:05
```

The transaction that creates the reservation is short.

---

# 21. Reservation Flow

```text
User
 ↓
POST /reserve
 ↓
Booking Service
 ↓
DB transaction
 ↓
Check seat
 ↓
Conditionally change AVAILABLE → RESERVED
 ↓
COMMIT
 ↓
Return reservation
```

Then:

```text
User pays
   ↓
PSP
   ↓
Payment Success
   ↓
RESERVED → BOOKED
```

---

# 22. Reservation with Expiration

Example table:

```text
seat_id
status
reserved_by
expires_at
```

Possible states:

```text
AVAILABLE
RESERVED
BOOKED
```

Example:

```text
A10 | RESERVED | U123 | 10:05
```

If current time is:

```text
10:06
```

the reservation is expired.

The system can treat it as available during the next claim attempt.

---

# 23. Correctness of Reservation

The key operation must be conditional and atomic.

Conceptually:

```sql
UPDATE seats
SET
    status = 'RESERVED',
    reserved_by = :userId,
    expires_at = :expiry
WHERE seat_id = :seatId
  AND (
       status = 'AVAILABLE'
       OR (status = 'RESERVED' AND expires_at < NOW())
  );
```

Then check:

```text
rows_updated == 1
```

means:

```text
Reservation succeeded
```

If:

```text
rows_updated == 0
```

another user already owns the seat.

---

# 24. Why This Works Under Concurrency

Suppose:

```text
User A → reserve A10
User B → reserve A10
```

Both execute the conditional update.

The database serializes the conflicting updates.

Result:

```text
User A → rows_updated = 1
User B → rows_updated = 0
```

Only one wins.

This is the important correctness property.

---

# 25. Expiration Should Be Checked During Claim

Do not depend only on a cron job.

Bad assumption:

```text
Reservation expires
      ↓
Cron runs
      ↓
Seat becomes available
```

There could be a delay between expiration and cron execution.

Instead:

```text
User tries to reserve
      ↓
System checks expires_at
      ↓
Expired reservation is treated as available
```

Cron can still clean up expired rows later.

### Important

> Cron is cleanup, not the correctness mechanism.

---

# 26. Why Have expires_at If We Already Have status?

Without `expires_at`:

```text
RESERVED
```

does not tell us whether the reservation is still valid.

With:

```text
status = RESERVED
expires_at = 10:05
```

we can answer:

```text
Is this reservation still valid?
```

using:

```text
current_time < expires_at
```

---

# 27. Cost of Status + Expiration

Advantages:

- Short DB transactions.
- No long-lived DB locks.
- Clear business state.
- Easy recovery from abandoned checkout.
- Works well with external payment.

Costs:

- Expired rows may remain until cleanup.
- Queries may need expiration checks.
- Indexing becomes important.

Useful indexes can include:

```text
(status, expires_at)
```

for cleanup and scanning.

---

# 28. Redis Enters the Picture

Now suppose we have multiple Booking Service replicas:

```text
              Load Balancer
                    ↓
       ┌────────────┼────────────┐
       ↓            ↓            ↓
    Pod 1         Pod 2         Pod 3
       ↓            ↓            ↓
             PostgreSQL
```

An in-process lock such as:

```java
synchronized(...)
```

only protects one JVM.

It does not coordinate:

```text
Pod 1 ↔ Pod 2 ↔ Pod 3
```

Therefore we need distributed coordination.

---

# 29. Distributed Lock Using Redis

Conceptually:

```text
SET lock:seat:A10 user123 NX EX 10
```

Meaning:

- `NX` → only set if the key does not exist.
- `EX 10` → automatically expire after 10 seconds.

Flow:

```text
Pod 1 → Redis SET NX → SUCCESS
Pod 2 → Redis SET NX → FAIL
Pod 3 → Redis SET NX → FAIL
```

Only one pod gets the lock.

---

# 30. Why Redis Helps

Without Redis:

```text
Pod 1 thinks seat is free
Pod 2 thinks seat is free
Pod 3 thinks seat is free
```

Redis provides a shared coordination point.

However:

> Redis lock is not the final source of truth for booking.

The database should still enforce the final authoritative state transition.

---

# 31. Redis Lock vs DB Reservation

These solve related but different problems.

### Redis distributed lock

Used for:

- Short-lived coordination.
- Reducing concurrent work.
- Protecting a critical section across service replicas.

### DB reservation

Used for:

- Durable business state.
- Reservation ownership.
- Expiration.
- Final correctness.

A robust design can use both:

```text
Request
  ↓
Redis coordination
  ↓
Short DB transaction
  ↓
AVAILABLE → RESERVED
```

---

# 32. Redis Race Conditions

Redis itself can have race conditions if multiple commands are used independently.

Bad:

```text
GET seat
↓
if available
↓
SET seat reserved
```

Two clients can both execute:

```text
GET → AVAILABLE
```

before either performs `SET`.

This is a classic:

> Check-then-act race.

Better:

```text
SET key value NX EX 60
```

because the operation is atomic.

---

# 33. Redis Lua Scripts

Sometimes one atomic Redis command is not enough.

Suppose we need:

```text
Check multiple seats
AND
reserve all of them
```

Example:

```text
A10
A11
A12
```

We want:

```text
All available → reserve all
Any unavailable → reserve none
```

Doing multiple commands independently can create partial updates.

Redis Lua allows multiple Redis operations to execute atomically on the Redis server.

Conceptually:

```text
Lua Script
    ↓
Check A10
Check A11
Check A12
    ↓
If all available
    reserve all
Else
    reserve none
```

This is useful for:

- Multi-seat reservation.
- Rate limiting.
- Distributed lock logic.
- Conditional counters.
- Atomic queue operations.

---

# 34. Multi-Seat Reservation

The business requirement is:

```text
User wants A10 + A11 + A12
```

We should avoid:

```text
A10 → success
A11 → success
A12 → failure
```

if the business expects an all-or-nothing reservation.

Possible approach:

```text
Request
  ↓
Redis/Lua coordination
  ↓
Short DB transaction
  ↓
Atomically reserve required inventory
```

The exact source of truth remains the database.

---

# 35. Booking vs Reservation vs Ticket

These terms should not be mixed.

## Reservation

Temporary hold.

```text
AVAILABLE → RESERVED
```

It expires.

## Booking

Completed purchase/order.

```text
RESERVED → BOOKED
```

It represents the purchase transaction.

## Ticket

Individual entitlement.

Example:

```text
Booking B123
 ├── Ticket A10
 ├── Ticket A11
 └── Ticket A12
```

---

# 36. Payment Problem

A simple synchronous flow is:

```text
POST /pay
   ↓
PSP
   ↓
success response
   ↓
mark booking paid
```

But external systems can fail.

Example:

```text
PSP charges user
   ↓
Backend never receives response
```

If we retry carelessly, the user may be charged twice.

---

# 37. Idempotency

Use an idempotency key.

Example:

```text
Idempotency-Key: booking-B123-payment
```

If the same request arrives multiple times:

```text
Request 1 → process payment
Request 2 → same idempotency key
Request 3 → same idempotency key
```

the system should not create multiple payments.

Also store unique PSP identifiers where appropriate.

---

# 38. Payment Webhook

A stronger architecture:

```text
Booking Service
      ↓
Create pending payment
      ↓
PSP
      ↓
PSP processes payment
      ↓
Payment Webhook
      ↓
Booking Service
      ↓
DB transaction
      ↓
RESERVED → BOOKED
```

Why webhook?

Because the payment provider can asynchronously notify us even if the original API response is lost.

---

# 39. Webhook Must Be Idempotent

Webhook providers may retry.

Example:

```text
PaymentSucceeded(P123)
PaymentSucceeded(P123)
PaymentSucceeded(P123)
```

Our system must safely process duplicates.

Use:

```text
unique PSP payment ID
```

or another unique event/payment identifier.

Conceptually:

```text
if payment P123 already processed:
    ignore duplicate
else:
    process P123
```

---

# 40. Complete Booking Flow

```text
User
 ↓
Select seats
 ↓
POST /reserve
 ↓
Redis coordination (optional)
 ↓
DB transaction
 ↓
AVAILABLE → RESERVED
 ↓
Reservation returned
 ↓
Create pending booking/payment
 ↓
PSP
 ↓
Payment succeeds
 ↓
Webhook
 ↓
Idempotency check
 ↓
DB transaction
 ↓
RESERVED → BOOKED
 ↓
Ticket issued
```

---

# 41. What If User Never Pays?

Reservation:

```text
expires_at = T
```

After expiration:

```text
RESERVED
   ↓
expired
   ↓
can be claimed again
```

A cleanup worker/cron can remove stale reservation data, but correctness is based on the expiration check during the booking operation.

---

# 42. Cache

Caching is useful because event systems are read-heavy.

Possible flow:

```text
Client
  ↓
Event Service
  ↓
Redis
  ↓
PostgreSQL
```

Cache:

- Event metadata.
- Venue details.
- Performer details.
- Static seat-map structure.

Do not blindly cache:

- Current seat ownership.
- Final booking state.

For volatile inventory:

```text
GET seats → snapshot
POST reserve → authoritative validation
```

---

# 43. Virtual Waiting Room

Now consider a major event.

Example:

```text
10M users
5K purchase-path capacity
```

If all 10M users directly call:

```text
POST /reserve
```

we can overload:

- API servers.
- Redis.
- DB.
- Payment systems.

So introduce:

```text
10M users
    ↓
Virtual Waiting Room
    ↓
Controlled admission
    ↓
Booking Service
```

The waiting room is an **admission-control mechanism**.

---

# 44. Waiting Room vs Waitlist

These are different.

## Virtual Waiting Room

Used when:

```text
Inventory still exists
BUT
demand is too high
```

Purpose:

> Control traffic.

## Waitlist

Used when:

```text
Inventory is sold out
AND
some inventory may return later
```

Purpose:

> Allocate returned inventory.

---

# 45. Waitlist

Suppose:

```text
Event E123
Tickets = SOLD OUT
```

Users join:

```text
U1
U2
U3
U4
```

Later:

```text
Ticket A10 returned
```

We can offer it to:

```text
U1
```

If U1 declines or times out:

```text
U2
```

and so on.

---

# 46. Durable Waitlist State

PostgreSQL can be the durable source of truth.

Example:

```text
waitlist_entry
-------------------------
id
event_id
user_id
status
created_at
offered_at
expires_at
ticket_id
```

States:

```text
ACTIVE
OFFERED
FULFILLED
DECLINED
EXPIRED
CANCELLED
```

---

# 47. Redis for Waitlist Ordering

Redis sorted sets can efficiently represent ordering.

Conceptually:

```text
waitlist:E123
```

with:

```text
score = enqueue sequence/time
member = user/entry ID
```

Then:

```text
lowest score
     ↓
next eligible user
```

Redis is useful for:

- Fast ordering.
- Short-lived offer tokens.
- TTL.
- Fast queue operations.

PostgreSQL remains the durable state.

---

# 48. DB + Redis Alignment

We need to avoid inconsistent states.

Example:

```text
DB says ACTIVE
Redis says user does not exist
```

Possible strategies:

### Strategy 1

Write DB first:

```text
DB
 ↓
Redis
```

### Strategy 2

Use an outbox/event:

```text
DB transaction
   ↓
Outbox
   ↓
Projector
   ↓
Redis
```

The second approach can provide stronger reliability for synchronization.

---

# 49. Waitlist Flow

```text
User
 ↓
POST /waitlist
 ↓
PostgreSQL
 ↓
Redis sorted set
```

When inventory returns:

```text
InventoryReturned event
        ↓
Waitlist Dispatcher
        ↓
Find next eligible user
        ↓
Short DB transaction
        ↓
ACTIVE → OFFERED
        ↓
Create offer
        ↓
Redis TTL
        ↓
Notify user
```

The user then enters the normal reservation/payment flow.

---

# 50. Why SKIP LOCKED Helps the Waitlist

Suppose multiple dispatcher workers run simultaneously.

Without coordination:

```text
Worker 1 → selects U1
Worker 2 → selects U1
```

Both may try to offer the same inventory.

PostgreSQL can use:

```sql
SELECT ...
FROM waitlist
WHERE status = 'ACTIVE'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

`SKIP LOCKED` lets workers skip rows already locked by another worker.

This helps parallelize queue processing.

---

# 51. Waitlist Offer Expiration

Suppose:

```text
U1 gets offer
expires_at = 10:10
```

If U1 does not accept:

```text
OFFERED → EXPIRED
```

Then:

```text
U2 gets the next offer
```

This prevents one inactive user from blocking inventory indefinitely.

---

# 52. Partitioning and Sharding

As the system grows, the database itself can become a bottleneck.

Possible reasons:

- Huge dataset.
- High write volume.
- Storage limits.
- Too many queries on one database.
- Geographic/tenant separation.
- Hot partitions.

Partitioning and sharding can help.

---

# 53. Partitioning vs Sharding

## Partitioning

Usually divides data within one database system.

Example:

```text
events_2026
events_2027
```

or:

```text
partition by region
```

Benefits:

- Query pruning.
- Easier data management.
- Smaller indexes per partition.

## Sharding

Distributes data across multiple database nodes.

Example:

```text
Shard 1 → Events A-F
Shard 2 → Events G-M
Shard 3 → Events N-S
Shard 4 → Events T-Z
```

Benefits:

- Horizontal storage scaling.
- More write capacity.
- More read capacity.

---

# 54. Important Sharding Limitation

Sharding does **not automatically solve a hot row**.

Suppose:

```text
Event E123
```

is assigned to:

```text
Shard 2
```

and millions of users want the same event.

All requests may still go to:

```text
Shard 2
```

Therefore:

```text
Sharding ≠ automatic hot-spot solution
```

You still need:

- Admission control.
- Reservation strategy.
- Caching where appropriate.
- Good data modeling.
- Possibly finer-grained inventory partitioning.

---

# 55. Final High-Level Architecture

```text
                           CLIENT
                              |
                              v
                         CDN / EDGE
                              |
                              v
                        LOAD BALANCER
                              |
                              v
                         API GATEWAY
                              |
             +----------------+----------------+
             |                                 |
             v                                 v
       Search Service                    Event Service
             |                                 |
             v                                 v
      Elasticsearch                      Redis Cache
      / OpenSearch                            |
                                               v
                                           PostgreSQL


                         BOOKING FLOW
                              |
                              v
                       Booking Service
                              |
                              v
                    Redis Coordination
                         / Lua
                              |
                              v
                       PostgreSQL
                              |
                              v
                   Reservation / Booking
                              |
                              v
                           PSP
                              |
                              v
                    Payment Webhook
                              |
                              v
                       Booking Service
                              |
                              v
                       PostgreSQL


                         SEARCH INDEX
                              |
                         PostgreSQL
                              |
                         CDC / Events
                              |
                              v
                          Indexer
                              |
                              v
                    Elasticsearch


                          WAITLIST
                              |
                              v
                         PostgreSQL
                              |
                              +----> Redis Sorted Set
                              |
                              v
                   InventoryReturned Event
                              |
                              v
                     Waitlist Dispatcher
                              |
                              v
                    Offer + TTL + Notify
                              |
                              v
                    Normal Reserve/Pay Flow


                    HIGH-DEMAND EVENT
                              |
                              v
                  Virtual Waiting Room
                              |
                              v
                   Controlled Admission
                              |
                              v
                      Booking Service
```

---

# 56. End-to-End Story

The entire design can be explained as a sequence of problems.

## Step 1 — Start Simple

```text
Client
 ↓
Backend
 ↓
PostgreSQL
```

Works initially.

---

## Step 2 — Discovery Becomes Heavy

Problem:

```text
Search queries become expensive.
```

Solution:

```text
Search Service
     ↓
Elasticsearch/OpenSearch
```

Why?

Because search is a specialized workload.

---

## Step 3 — Search and Event Traffic Diverge

Problem:

```text
Search spike
```

should not require scaling:

```text
Event detail APIs
```

Solution:

```text
Search Service
Event Service
```

independent scaling.

---

## Step 4 — Reads Become Heavy

Problem:

```text
Millions of users
read event details.
```

Solution:

```text
Redis / CDN
```

for suitable data.

---

## Step 5 — Double Booking Appears

Problem:

```text
Two users want the same seat.
```

Solution:

```text
Atomic DB state transition
```

---

## Step 6 — Long DB Lock Is Too Expensive

Naive approach:

```text
FOR UPDATE
 ↓
User pays
 ↓
COMMIT
```

Problem:

```text
DB connections remain occupied.
```

Solution:

```text
AVAILABLE
   ↓
RESERVED
   ↓
payment
   ↓
BOOKED
```

with:

```text
expires_at
```

---

## Step 7 — Multiple Booking Pods

Problem:

```text
in-memory lock
```

doesn't coordinate different service replicas.

Solution:

```text
Redis distributed coordination
```

But:

```text
DB remains authoritative.
```

---

## Step 8 — Multi-Seat Atomicity

Problem:

```text
A10 success
A11 success
A12 failure
```

Solution:

```text
Redis Lua / atomic coordination
+
DB transaction
```

depending on the exact consistency model.

---

## Step 9 — Payment Reliability

Problem:

```text
PSP succeeds
backend response is lost
```

Solution:

```text
Payment webhook
+
idempotency
```

---

## Step 10 — Massive Traffic Spike

Problem:

```text
10M users
```

hit the purchase path.

Solution:

```text
Virtual Waiting Room
```

This protects the booking infrastructure.

---

## Step 11 — Sold-Out Event

Problem:

```text
No inventory available.
```

But later:

```text
Cancellation / expiration / refund
```

returns inventory.

Solution:

```text
Waitlist
```

---

## Step 12 — Data Scale Becomes Huge

Problem:

```text
One database is no longer sufficient.
```

Solution:

```text
Partitioning / Sharding
```

but still account for hot events.

---

# 57. Technology Decision Cheat Sheet

| Problem | Possible Solution | Why |
|---|---|---|
| Basic event storage | PostgreSQL | Simple and reliable |
| Structured filtering | SQL indexes | Efficient indexed queries |
| Moderate full-text search | PostgreSQL FTS | Avoid unnecessary infrastructure |
| Large/sophisticated search | Elasticsearch/OpenSearch | Specialized search workload |
| Event metadata read load | Redis/CDN | Reduce DB load |
| Double booking | Conditional DB update | Authoritative correctness |
| Short cross-pod coordination | Redis lock | Shared coordination |
| Multi-command Redis atomicity | Lua | Atomic server-side logic |
| Long payment duration | Reservation TTL | Avoid long DB locks |
| Payment response loss | Webhook | Async confirmation |
| Duplicate payment/webhook | Idempotency | Safe retries |
| Huge traffic spike | Virtual waiting room | Admission control |
| Sold-out returned inventory | Waitlist | Reallocate returned inventory |
| Huge DB | Partitioning/sharding | Horizontal/data scaling |
| Parallel waitlist workers | SKIP LOCKED | Avoid duplicate work |

---

# 58. Important Interview Distinctions

## Reliability vs Fault Tolerance

Reliability:

> The system performs correctly and remains available over time.

Fault tolerance:

> The system continues operating despite failures.

Fault tolerance is one mechanism that helps improve reliability.

---

## Reliability vs Consistency

Reliability:

> Can users depend on the system to work correctly and remain available?

Consistency:

> Do different reads/replicas observe data according to the chosen consistency guarantee?

A system can be:

```text
Highly available
+
Eventually consistent
```

and still be reliable for use cases where eventual consistency is acceptable.

---

## Cache vs Source of Truth

```text
Cache
  ↓
Fast copy
```

versus:

```text
Database
  ↓
Authoritative state
```

Never let a stale cache decide final seat ownership.

---

## Lock vs Reservation

Lock:

> Technical mechanism for controlling concurrent access.

Reservation:

> Business state saying a user temporarily owns inventory.

A lock should normally be short-lived.

A reservation can last several minutes.

---

# 59. Common Failure Scenarios

## DB Failure

Possible protections:

- Replication.
- Failover.
- Backups.
- Retry carefully.
- Idempotent operations.

---

## Redis Failure

Do not blindly assume Redis is the source of truth.

For booking correctness:

```text
DB authoritative
```

Redis can provide:

```text
coordination / caching
```

---

## Elasticsearch Failure

Search can temporarily degrade.

Possible fallback:

```text
PostgreSQL search
```

or return a controlled error.

Booking should continue to rely on the authoritative DB/inventory path.

---

## Payment Webhook Delayed

Booking can remain:

```text
PENDING_PAYMENT
```

until the payment state is confirmed.

Do not assume:

```text
No webhook yet = payment failed
```

---

## User Abandons Checkout

Reservation eventually expires:

```text
RESERVED
   ↓
expires_at reached
   ↓
available for future claim
```

---

## Duplicate Webhook

Use:

```text
unique payment/event ID
```

and idempotent processing.

---

# 60. Interview Decision Tree

### Q: Why Elasticsearch?

Answer:

> SQL search may become expensive at scale, while Elasticsearch is optimized for full-text search, filtering, ranking, fuzzy matching and autocomplete. PostgreSQL remains the source of truth.

### Q: Why separate Search Service?

Answer:

> Search and event-detail traffic have different workloads and scaling characteristics, so separating them allows independent scaling and optimization.

### Q: Why Redis?

Answer:

> With multiple service replicas, an in-memory lock works only inside one process. Redis provides shared coordination across replicas.

### Q: Why not rely only on Redis?

Answer:

> Redis is useful for coordination, but the database should remain authoritative for durable inventory state and final correctness.

### Q: Why reservation?

Answer:

> Holding a database lock during payment would consume DB connections for seconds or minutes. A short transaction creates a time-bound business reservation instead.

### Q: Why expires_at?

Answer:

> It lets the system determine whether a reservation is still valid without depending on a cleanup job.

### Q: Why webhook?

Answer:

> Payment and our database are separate systems. A webhook provides asynchronous payment confirmation even when the original payment response is lost.

### Q: Why idempotency?

Answer:

> Network retries and webhook retries can duplicate requests. Idempotency ensures the same logical operation is processed safely only once.

### Q: Why Lua?

Answer:

> Lua lets multiple Redis operations execute atomically, which is useful for multi-step conditional operations such as multi-seat reservation or rate limiting.

### Q: Why virtual waiting room?

Answer:

> It limits admission to the booking path during extreme demand and protects downstream services from a traffic spike.

### Q: Why waitlist?

Answer:

> A waitlist handles inventory that becomes available after sell-out, whereas a virtual waiting room only controls traffic while inventory is still available.

### Q: Does sharding solve hot events?

Answer:

> Not necessarily. If millions of requests target the same event/partition, they can still concentrate on one shard. Hotspot management requires additional techniques such as admission control and careful inventory design.

---

# 61. Final Mental Model

Remember the system as this chain:

```text
DISCOVERY
   ↓
Search Service
   ↓
Elasticsearch

EVENT DETAILS
   ↓
Event Service
   ↓
Redis
   ↓
PostgreSQL

INVENTORY
   ↓
Booking Service
   ↓
Redis coordination
   ↓
Short DB transaction
   ↓
AVAILABLE → RESERVED
   ↓
Payment
   ↓
Webhook
   ↓
Idempotent confirmation
   ↓
RESERVED → BOOKED

EXTREME DEMAND
   ↓
Virtual Waiting Room
   ↓
Controlled Booking Traffic

SOLD OUT
   ↓
Waitlist
   ↓
Inventory Returned
   ↓
Next Eligible User
   ↓
Normal Reservation Flow

DATA SCALE
   ↓
Partitioning / Sharding
```

The most important interview skill is not naming technologies.

It is explaining:

```text
What problem appeared?
        ↓
Why did the current design fail?
        ↓
What solutions are possible?
        ↓
What trade-off does each solution have?
        ↓
Why did we choose the final solution?
```
