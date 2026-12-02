# URL Shortener HLD — Interview Notes

Simple, sequential notes: each design choice is introduced because of a requirement or a limitation in the previous step.

---

## 0. The 60-second explanation

A URL shortener takes a long URL, creates a short link, stores the mapping, and redirects visitors when they open the short link.

Example:

```text
Long URL:  https://example.com/products/mobile/phone
Short URL: https://sho.rt/aB7xP2q
```

The system is usually **read-heavy**: people create links occasionally, but popular links may be opened millions of times.

Our basic design will be:

- Stateless application instances behind a load balancer.
- A relational database as the durable source of truth.
- A unique short-code generation strategy.
- Redis cache for frequently opened links.
- Replicas and sharding only when measured traffic requires them.
- Clear handling for expiry, failures, and concurrent requests.

## Interview order

```text
1. Requirements and assumptions
2. Traffic and storage estimates
3. APIs and data model
4. Basic architecture and request flows
5. Short-code generation options
6. Database and concurrency correctness
7. Scale the read path
8. Scale the write path
9. Read replicas and consistency
10. Reliability and fault tolerance
11. Caching strategy
12. Security and observability
13. Bottlenecks and trade-offs
```

The main idea is to **start simple, identify the next bottleneck, and optimize only when needed**.

---

# 1. Clarify the requirements

Ask questions that can change the design.

## 1.1 Functional requirements

Core features:

1. A user submits a long URL and receives a short URL.
2. A visitor opens the short URL and gets redirected to the original URL.
3. Each short code must identify only one mapping.
4. If expiry is supported, an expired link must stop working.

Clarify optional features:

- Can users choose a custom alias such as `/sale`?
- Can a link expire?
- Should the same long URL reuse the same short code, or should each creation request get a new code?
- Can users delete or disable links?
- Do we need click analytics?
- Do we need user accounts or custom domains?

Do not design every optional feature unless the interviewer asks for it.

## 1.2 Important difference: duplicate long URLs

Suppose two people submit the same long URL.

**Option A — create a new short link for each request**

```text
User A submits URL X -> code A1 -> URL X
User B submits URL X -> code B2 -> URL X
```

This allows separate expiry dates, ownership, campaigns, or analytics.

**Option B — reuse the same short link**

```text
User A submits URL X -> code A1
User B submits URL X -> code A1
```

This saves rows, but both users share the same mapping and may not be able to manage it independently.

**Default for the interview:** create a new short code for each creation request unless deduplication is explicitly required.

Remember: every short code must map to one destination. The reverse is not necessarily true; multiple short codes can point to the same long URL.

---

# 2. Define non-functional requirements

These describe how well the system should work.

- **Low latency:** redirects should be fast.
- **High availability:** visitors should still be served when an application instance fails.
- **Durability:** after a successful create response, the mapping should not be lost under the agreed failure guarantees.
- **Uniqueness:** two mappings must not claim the same short code.
- **Scalability:** the system should handle growth in links and redirects.
- **Expiry correctness:** an expired link must not work just because an old cache entry exists.
- **Security:** validate input and limit abuse.

The exact targets depend on the interviewer. For example, a target of under 100 ms for a redirect is an assumption, not a universal rule.

**Consistency is not one single setting for the whole system.**
- Code uniqueness must be protected.
- A successful create operation must be durable enough for the stated requirement.
- A read from a replica may briefly lag behind a recent write.
- Analytics can often update asynchronously.

---

# 3. Estimate traffic and storage

Estimates help us decide which part may become a bottleneck. State your assumptions clearly.

Example assumptions:

- 10 million new links per day.
- 100 redirects for each creation on average.
- 10 years of retention.
- Average original URL length: about 100 bytes.

## 3.1 Average write rate

```text
10,000,000 new links / 86,400 seconds
≈ 116 link creations per second
```

Peak traffic can be several times the average, so ask about peak-to-average ratio if it matters.

## 3.2 Average read rate

If there are 100 redirects per new link:

```text
10,000,000 × 100 = 1,000,000,000 redirects per day

1,000,000,000 / 86,400
≈ 11,574 redirects per second
```

This example shows why redirects may need more capacity than link creation.

## 3.3 Storage estimate

```text
10 million links/day × 365 days × 10 years
= 36.5 billion links
```

This is only an example. If the actual rate is lower, storage needs will be much lower.

A stored mapping uses more than the original URL bytes. It also needs the short code, timestamps, expiry/status fields, database row overhead, and indexes. Replicas, backups, and indexes also consume storage.

**Conclusion from these estimates:** optimize the redirect path first if reads dominate, but do not assume one database is insufficient before estimating the real workload.

---

# 4. APIs and data model

## 4.1 APIs

### Create a short URL

```http
POST /api/urls
Content-Type: application/json

{
  "longUrl": "https://example.com/products/123",
  "expiresAt": "2027-01-01T00:00:00Z"
}
```

Example response:

```json
{
  "shortUrl": "https://sho.rt/aB7xP2q",
  "shortCode": "aB7xP2q"
}
```

Expiry is optional if the product supports it.

### Redirect

```http
GET /aB7xP2q
```

If the code exists and is valid, return a redirect response to the long URL.

Possible responses:
- `302 Found`: a good default when the service should retain control over redirects and link expiry.
- `301 Moved Permanently`: useful for permanent redirects, but browsers and other clients may cache it and skip future requests to the shortener.
- `404 Not Found`: unknown code.
- `410 Gone`: expired or intentionally removed link, if this is the chosen product behavior.

## 4.2 Data model

A basic relational table could be:

```sql
CREATE TABLE url_mapping (
    id BIGINT PRIMARY KEY,
    short_code VARCHAR(20) NOT NULL UNIQUE,
    long_url TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP NULL,
    status VARCHAR(20) NOT NULL
);

CREATE INDEX idx_url_mapping_short_code
    ON url_mapping(short_code);
```

The unique constraint already creates a unique index in many relational databases; exact behavior depends on the database. The important requirement is that `short_code` is uniquely enforced.

The database is the **source of truth**. Redis is a speed-up layer and should not be the only place where a mapping exists.

---

# 5. Basic architecture

Start with a simple design before adding scaling components.

```text
                   +------------------+
Client ----------> | Load Balancer    |
                   +---------+--------+
                             |
                +------------+------------+
                |                         |
        +-------v-------+         +-------v-------+
        | App Instance 1|         | App Instance 2|
        +-------+-------+         +-------+-------+
                |                         |
                +------------+------------+
                             |
                    +--------v--------+
                    | Relational DB   |
                    | url mappings    |
                    +-----------------+
```

Application instances are stateless: they do not keep the only copy of a mapping in local memory. Any healthy instance can handle a request.

Why begin here?
- It is easy to understand and operate.
- The load balancer can send traffic to healthy instances.
- More application instances can be added when application CPU or request capacity becomes a problem.
- The database provides durable storage and uniqueness checks.

Next, we must decide how to create short codes safely.

---

# 6. Short-code generation: compare the options in order

The code must be short, unique, and practical to generate at the expected write rate.

## 6.1 Option 1 — Hash the long URL

A hash function such as SHA-256 or MD5 converts an input into a fixed-size result.

Example:

```text
Long URL -> SHA-256 -> long hash string
```

### Problem 1: the full hash is too long

A SHA-256 digest is 256 bits. Written as hexadecimal, it takes 64 characters. That is longer than we want for a short URL.

### Problem 2: truncating the hash can cause collisions

We could keep only the first 7 or 8 characters, but different URLs can share the same shortened part.

```text
URL A -> hash starts with aB7xP2q
URL B -> hash starts with aB7xP2q
```

Now both URLs would claim the same code. We would still need a database unique constraint and collision handling.

### Problem 3: identical input produces identical output

The same exact URL gives the same hash. This can be useful for deduplication, but may be unwanted if each create request needs its own link.

**Conclusion:** hashing is deterministic, but a truncated hash does not guarantee a unique short code.

## 6.2 Option 2 — Generate a random code

Generate a random Base62 string, for example `aB7xP2q`.

Base62 uses 62 characters:
- `0–9`
- `a–z`
- `A–Z`

For a 7-character code, there are `62^7`, or about 3.52 trillion, possible codes.

### What is the problem?

Two app instances can independently generate the same code.

```text
Instance A generates aB7xP2q
Instance B generates aB7xP2q
```

A single instance can also generate a duplicate later. Having only one instance does **not** guarantee uniqueness; it only removes the possibility of two instances generating the same code at the same time. Randomness can repeat across different requests on one instance too.

### How do we handle it?

1. Put a database `UNIQUE` constraint on `short_code`.
2. Try to insert the mapping.
3. If the database reports a duplicate code, generate another code.
4. Retry a limited number of times, such as 3–5 attempts.
5. If all attempts fail, return a controlled error and alert/measure the issue.

Do not rely only on “check whether the code exists, then insert.” Two requests can both check before either one inserts. The database constraint handles this race safely.

### How likely is a collision?

Let:
- `S` = number of possible codes.
- `n` = number of codes already stored.

For a uniformly random next code:

```text
Chance the next code is already in use ≈ n / S
```

For a 7-character Base62 code, `S ≈ 3.52 trillion`. If one billion codes already exist:

```text
1 billion / 3.52 trillion ≈ 0.0284%
```

This is the chance for the **next attempt**, not the chance that any collision has ever happened in the entire history of the system. Across many attempts, collisions become more likely.

### Does random code generation scale well?

It avoids a shared counter, so each app instance can generate a candidate independently. The cost is collision handling and database retries. A larger code space reduces collisions but makes links longer.

**Conclusion:** random codes can work well, but uniqueness comes from the database constraint plus retry logic—not from randomness alone.

## 6.3 Option 3 — Global counter + Base62

Instead of generating a random string, assign every new link a unique number:

```text
Request A -> ID 1001
Request B -> ID 1002
Request C -> ID 1003
```

Then encode the number using Base62 to make it shorter.

Base62 is an encoding method. If IDs are unique, their Base62 encodings are unique too.

### Why not use an in-memory counter in each app instance?

```text
Instance A counter: 1, 2, 3...
Instance B counter: 1, 2, 3...
```

Both instances can generate ID 1. Each instance does not know what IDs the other instance has used.

So we need a shared allocator, or a safe distributed ID scheme.

### Use Redis INCR

Redis supports atomic `INCR` on a key:

```text
App instances -> Redis INCR url_counter -> unique ID
```

Concurrent calls get different values as long as the counter state is not rolled back or reset incorrectly.

Advantages:
- Simple to understand.
- No random-code collision retries are normally needed.
- Each ID can be encoded as Base62.

But this introduces a new problem: **all creates depend on the same counter service and key**.

## 6.4 Global counter failure: what if Redis goes down?

Redis may be configured with persistence and replication, but neither should be described as an automatic guarantee that the latest counter value can never be lost.

Suppose the counter reached 5,000, and a failure/recovery brings it back as 4,950. If the system starts allocating IDs from 4,951 again, IDs may be reused.

That can cause a duplicate short code. A database unique constraint may detect the duplicate, but it does not fix the counter or automatically make the allocator safe.

### Recovery options

**Option A — Persist and replicate Redis carefully**
- Configure persistence and replication.
- Understand the possible amount of lost data during failover.
- Do not assume replication always means every latest write has reached the replica.
- Ensure recovery does not silently reset the counter to a lower value.

This improves recovery but must be designed against the required durability target.

**Option B — Recover the counter from the database**
- Stop or pause new ID allocation.
- Find the highest ID already stored in the database.
- Set the counter to a value greater than that ID.
- Resume writes only after the allocator is safe.

This can be slow for a very large table unless the design keeps an efficient way to find the highest allocated ID. It also needs coordination so no other writer allocates IDs during recovery.

**Option C — Reserve ranges of IDs**
- Redis allocates a block of IDs at a time.
- Each app instance uses its own reserved block locally.
- This reduces how often apps need Redis.
- The range allocator still needs safe recovery so a previously allocated range is never assigned again.

**Option D — Use a distributed ID generator**
- Generate IDs locally using time, a unique worker ID, and a sequence.
- Avoid a Redis request for every new URL.
- This removes the single counter from the per-request path, but makes worker ID assignment and clock handling more complex.

**Practical lesson:** Redis `INCR` is atomic, but atomicity is not the same as durability or safe failover.

## 6.5 Option 4 — Preallocated, non-overlapping ID ranges

A range allocator gives each app instance a different block of IDs.

Example:

```text
Range allocator gives Instance A: 1,000,000–1,000,999
Range allocator gives Instance B: 1,001,000–1,001,999
Range allocator gives Instance C: 1,002,000–1,002,999
```

Each instance can allocate IDs from its range locally without calling Redis for every URL.

### Why is this better than one Redis INCR per URL?

If 1,000 URLs are created, one-at-a-time allocation may need 1,000 Redis calls. Reserving a block of 1,000 IDs may need one range-reservation call.

### What are the trade-offs?

- A crashed instance may leave some IDs unused. That is fine; gaps are allowed.
- Ranges must never overlap.
- A range must never be handed out again after a failure unless the system can prove it was never used.
- Range reservation must be atomic and durable enough for the required safety.
- When an instance runs out of IDs, it must reserve another range before using more.

The important rule is: **unused IDs are okay; reused IDs are not**.

## 6.6 Option 5 — Distributed ID generator (Snowflake-style)

For a larger distributed system, each app instance can generate IDs locally from a structured number. A common idea is to combine:

- A timestamp.
- A worker ID that identifies the generator.
- A sequence number for IDs generated in the same time unit.

An illustrative 64-bit layout is:

```text
timestamp bits | worker ID bits | sequence bits
```

One common example uses 41 timestamp bits, 10 worker bits, and 12 sequence bits. With that layout, 10 worker bits allow up to 1,024 worker IDs, and 12 sequence bits allow up to 4,096 IDs per worker per millisecond. These numbers are an example, not a universal Snowflake format.

### What can go wrong?

- Two active instances use the same worker ID.
- The system clock moves backwards.
- One worker generates more IDs in a time unit than its sequence field can hold.
- A worker restarts and reuses an ID range unsafely.

The generator must handle these cases explicitly.

### How do we assign worker IDs?

A coordination system such as ZooKeeper, or a database-backed allocator, can assign worker IDs when instances start. It should not need to be called for every generated ID.

But worker ID reuse must be safe. If a machine becomes unreachable, a coordination system may think its lease expired while the old process is still running. The system needs safe ownership/lease rules, fencing, delayed reuse, or another mechanism to prevent two active processes from using the same worker ID.

### When is this useful?

It reduces per-ID network calls and avoids a single global counter on the hot path, but it is more complex to operate correctly.

## 6.7 Compare the code-generation choices

| Strategy | Main issue | When it can fit |
|---|---|---|
| Full hash | Too long | Usually not suitable as the visible code |
| Truncated hash | Collisions possible | When deterministic output is useful and collisions are handled |
| Random Base62 | Collisions possible; retry required | Simple systems that can tolerate retries |
| Global counter + Base62 | Counter dependency and failover safety | Simple systems needing unique IDs |
| Preallocated ranges | Range management and unused IDs | Higher write rate with fewer allocator calls |
| Snowflake-style ID | Worker ID, clock, and sequence management | Larger distributed systems needing local ID generation |

**Recommended interview progression:** explain hashing first, then random codes, then a global counter, then ranges, and finally a distributed ID generator. Each option addresses a limitation of the previous one but adds its own trade-off.

For a baseline design, a safe unique ID allocator plus Base62 is a reasonable choice. Keep the database unique constraint as a final guardrail.

---

# 7. End-to-end create and redirect flows

Now that code generation is understood, connect it to the request flow.

## 7.1 Create flow

```text
Client
  |
  v
Load balancer
  |
  v
Application instance
  |
  +--> Validate URL and expiry
  |
  +--> Allocate a unique ID
  |      (or generate a random code and retry on collision)
  |
  +--> Convert ID to Base62 if using numeric IDs
  |
  +--> Insert mapping into database
  |
  +--> If insert succeeds, optionally populate cache
  |
  v
Return short URL
```

Do not return success until the mapping has reached the required durability level. If the database insert fails, do not return a link that was never saved.

If using random codes, the app handles a duplicate-key error by generating a new candidate and retrying. If using numeric IDs, the allocator must guarantee unique IDs; the database constraint still protects against bugs or allocator failures.

## 7.2 Redirect flow before caching

```text
Visitor opens /aB7xP2q
          |
          v
Load balancer -> Application
          |
          v
Look up short_code in database
          |
          v
Check status and expiry
          |
          v
Return 302 redirect to long URL
```

The lookup must use an index on `short_code`; otherwise, the database may scan many rows as the table grows.

Since redirects usually outnumber creates, the next step is to scale the read path.

---

# 8. Scale the read path

First scale the application tier:

- Keep app instances stateless.
- Add more instances behind the load balancer.
- Use autoscaling based on measured CPU, request rate, latency, or queueing.
- Configure timeouts and connection pools carefully.

If the database is now the bottleneck, improve the lookup path:
- Ensure `short_code` is indexed.
- Cache popular mappings.
- Add read replicas if reads still exceed primary database capacity.
- Consider sharding only when one database can no longer meet the required workload.

Do not split the application into separate read and write services automatically. Separate services can scale independently, but add deployment, routing, and operational complexity. Start with one service if that is enough.

---

# 9. Scale the write path

The write path creates mappings and allocates IDs. It may have a much lower request rate than redirects, so start simple.

## 9.1 Start with one primary database

A single PostgreSQL or MySQL primary can be a reasonable starting point for many URL shorteners.

The next step should be based on measurements:
- Is the database CPU high?
- Are writes waiting on locks or disk?
- Is the connection pool saturated?
- Is storage/index growth becoming difficult?
- Is the ID allocator too slow?

Do not choose a database based only on a claim that a URL shortener must use NoSQL. A relational database gives useful features such as unique constraints, indexes, and transactions.

## 9.2 Increase capacity before adding complexity

Possible steps:

1. Improve indexes and slow queries.
2. Increase database capacity if the instance is undersized.
3. Tune connection pools to match database capacity. Increasing pool size without limits can overload the database.
4. Batch operations where appropriate.
5. Add replicas for reads; replicas do not automatically increase write capacity on the primary.
6. Partition or shard if a single database has become a measured bottleneck.

## 9.3 Sharding the mapping table

Sharding means splitting rows across multiple database groups.

For example:

```text
short_code -> shard selection -> database shard
```

A stable key such as `short_code` can be used to choose the shard, so the system knows where to find a mapping.

Before sharding, decide:
- How a code maps to a shard.
- How uniqueness is guaranteed across shards.
- How to rebalance data when adding shards.
- How backups and failover work for each shard.

If each shard generates IDs independently, IDs may overlap. Use a globally unique ID scheme, disjoint ID ranges, or another strategy designed for sharding. A unique constraint on one shard cannot by itself prevent the same code from being created on a different shard.

**Key principle:** start with one primary and scale only when workload measurements justify the extra complexity.

---

# 10. Read replicas and consistency

A read replica copies data from the primary database and can serve read queries. This can increase read capacity, but it introduces an important issue: **replication lag**.

With asynchronous replication, the primary may accept a new mapping before the replica has received it.

Example:

```text
1. App writes code A1 -> URL X to primary.
2. Primary confirms the write.
3. Visitor immediately opens A1.
4. Redirect request reads from a replica.
5. Replica has not received A1 yet.
6. Visitor may incorrectly get "not found" for a short time.
```

## Ways to handle this

- **Populate the cache after a successful create:** the redirect may find the mapping in cache immediately.
- **Read from the primary for a short period after creation:** useful when immediate visibility is required.
- **Read-after-write routing:** route a user's immediate follow-up read to the primary.
- **Accept a short delay:** only if the product requirements allow a newly created link to take a little time to become visible.

Cache population helps, but it is not a complete guarantee if cache writes fail or the cache entry is evicted. If immediate read-after-write is a hard requirement, keep a reliable path to the primary or use an appropriate consistency mechanism.

## What must be consistent?

- **Unique codes:** must never be assigned to two different mappings.
- **Creation durability:** a successful response should mean the mapping is saved to the agreed durability level.
- **Read-after-write:** a new link should resolve promptly if the product promises that behavior.
- **Analytics:** counts may often update later.
- **Expiry/revocation:** stale cache or replica data must not allow a link to work beyond its permitted lifetime.

Do not say “the system is eventually consistent” without explaining which data can be delayed and which correctness rules cannot be broken.

---

# 11. Reliability and fault tolerance

Reliability means the service works correctly and consistently over time. Fault tolerance means it can continue operating, possibly with reduced functionality, when a component fails.

Design the response to each failure rather than just saying “we will use replicas.”

## 11.1 Application instance fails

**Problem:** one app instance crashes or becomes unhealthy.

**Plan:**
- The load balancer stops sending it new requests.
- Other healthy instances continue serving traffic.
- Keep application instances stateless so another instance can handle the next request.
- Use health checks and automatic restart/replacement.

## 11.2 Redis cache fails

**Problem:** cache reads/writes fail or Redis is unavailable.

**Plan:**
- Redirect requests can fall back to the database if it is healthy.
- Set short timeouts and avoid letting slow Redis calls hold up every request.
- Use a circuit breaker or controlled fallback if needed.
- Ensure the database has enough capacity for a cache outage; otherwise, a cache failure can overload the database.
- Cache is not the only durable copy of mappings.

For cache writes during creation, do not lose the database mapping just because Redis is unavailable. The database write is the main operation; cache population can be retried or skipped according to the design.

## 11.3 Database primary fails

**Problem:** new mappings cannot be written, and cache misses may not be resolved.

**Plan:**
- Use a properly configured standby/replica and a tested failover process.
- During failover, creation may need to pause until the new primary is safe to accept writes.
- Redirects for already-cached links may continue, but only relying on cache is not a complete solution.
- Backups are required for recovery from accidental deletion or corruption.

Replication is not the same as backup: a bad delete can also be replicated. Keep backups and test restoration.

## 11.4 Redis counter/ID allocator fails

**Problem:** new link creation cannot safely allocate IDs.

**Plan depends on the chosen strategy:**
- With a global counter, pause allocation until the counter is recovered safely. Do not reset it to an unverified lower value.
- Recover from a known durable state or reconcile against allocated IDs before writes resume.
- With preallocated ranges, an instance may continue using its already reserved range only if it is guaranteed not to overlap with another range and the range remains safe to use.
- With a distributed ID generator, instances can continue only if worker IDs, clocks, and sequences remain safe.

Redirects may continue while creation is paused, provided the database/cache path is healthy.

## 11.5 Network failure or timeout

A timeout does not always mean the operation failed. For example, a create request may be committed to the database while the response is lost.

If the client retries, it may create another link. If the product requires safe retry behavior, use an idempotency key or another request-deduplication mechanism. Do not assume every timed-out write was rolled back.

## 11.6 Expiry and cache correctness

If a link expires at a known time:
- Do not cache it beyond its remaining lifetime.
- Check expiry before redirecting on a cache miss.
- If a cached entry can outlive a status change, invalidate it or check status using a design that meets the required correctness.
- Treat expiry and deletion/revocation as separate rules if they have different behavior.

## 11.7 Recovery checklist

For each dependency, define:
- What stops working?
- What continues working?
- What fallback is used?
- What data could be lost?
- How does recovery avoid duplicate IDs or stale redirects?
- What metric or alert detects the failure?

---

# 12. Caching strategy

Because redirects usually dominate traffic, caching can reduce both latency and database load.

## 12.1 What should be cached?

Cache a mapping such as:

```text
Key:   short_code:aB7xP2q
Value: long URL + status + expiry information
```

Cache the fields needed to make the redirect decision. Do not cache only the long URL if status and expiry rules also matter.

## 12.2 Cache-aside redirect flow

```text
Visitor opens short URL
          |
          v
Application checks Redis
          |
     +----+----+
     |         |
    Hit       Miss
     |         |
     |         v
     |     Query database by indexed short_code
     |         |
     |         v
     |     Check existence, status, and expiry
     |         |
     |         v
     |     Put valid mapping in Redis with safe TTL
     |         |
     +----+----+
          |
          v
Return redirect, or not-found/expired response
```

A cache hit avoids the database lookup. A cache miss falls back to the database.

## 12.3 TTL and invalidation

TTL means how long a cache entry may remain before it expires automatically.

- For a link with an expiry time, the cache TTL must not extend beyond the link's remaining lifetime.
- For deletion or revocation, invalidate the cache entry or use a stricter status-checking design.
- A short TTL reduces stale data but causes more database lookups.
- A long TTL improves cache hit rate but can keep stale data longer.

## 12.4 Cache stampede

A cache stampede happens when a popular key expires and many requests miss at once, all hitting the database.

Ways to reduce it:
- Add a small random variation to TTLs for many keys.
- Use request coalescing/single-flight so one request loads a missing key while others wait for that result.
- Refresh popular entries before they expire.
- Use a short-lived local cache where appropriate.
- Protect the database with concurrency limits and timeouts.

## 12.5 Hot keys

A hot key is one cache key requested much more often than others. A viral short link can become a hot key.

Possible solutions:
- Cache it close to the application, such as in a small local cache with a short TTL.
- Use Redis replicas or a cache setup that supports distributing reads.
- Use request coalescing and rate limiting.
- Scale the redirect application tier.

**Important:** splitting one key into multiple keys is not automatically safe. It works only if the application knows how to read/write the split representation correctly. For a simple read-only URL mapping, local caching or read replicas are often easier choices.

---

# 13. Security and abuse prevention

A URL shortener can be abused to hide malicious destinations, so basic protections matter.

- Validate that the submitted URL has an allowed scheme, usually `http` or `https`.
- Rate-limit link creation and suspicious traffic.
- Use authentication/authorization for private links, deletion, or admin APIs.
- Do not treat an unguessable-looking code as authorization.
- Avoid exposing sequential IDs if code guessing is a concern; opacity helps but does not replace rate limits.
- If the service fetches submitted URLs for previews, defend against SSRF. A basic shortener should not fetch arbitrary destinations unless needed.
- Use HTTPS for the short domain.
- Avoid logging sensitive URL query parameters unnecessarily.
- Consider abuse reporting and phishing/malware controls if they are in scope.

---

# 14. Observability

Measure the parts that can become bottlenecks or fail silently.

## Metrics

- Create and redirect request rates.
- p50, p95, and p99 latency.
- Error rates by endpoint.
- Cache hit/miss rate and evictions.
- Database query latency, slow queries, and connection-pool usage.
- Read-replica lag.
- ID allocator latency, failures, range usage, and range exhaustion.
- Random-code duplicate-key errors and retry counts.
- Expired-link responses.
- Failover events and dependency availability.

## Logs and traces

- Request/correlation ID.
- Endpoint, status, latency, and dependency timings.
- Trace cache miss → database lookup → redirect.
- Avoid logging full sensitive URLs when not required.

Alert on increasing p99 latency, database saturation, a falling cache hit rate, allocator failure, growing replica lag, or an unexpected spike in code collisions.

---

# 15. Bottlenecks and trade-offs

This section comes near the end because each trade-off follows from the design and the constraints discussed above.

| Area | Simple choice | When it becomes a problem | Possible next step |
|---|---|---|---|
| Code generation | Random Base62 | More collisions/retries at scale | Larger code space or unique IDs + Base62 |
| ID allocation | One Redis counter | Dependency, per-write network call, failover risk | Safe range allocation or distributed IDs |
| Application | One stateless service | Read/write traffic needs different scaling | Separate read/write services if justified |
| Database | One relational primary | CPU, I/O, storage, or write capacity is insufficient | Tune, scale up, then consider sharding |
| Redirect reads | Indexed database lookup | Too many repeated reads | Redis cache |
| Popular links | Shared cache only | Hot keys or stampedes | Local cache, request coalescing, cache replicas |
| Read capacity | Primary handles reads and writes | Read workload overloads primary | Read replicas with a lag strategy |
| Consistency | Read from any replica | New links may briefly appear missing | Cache population or read-after-write routing |
| Cache TTL | Long TTL | Stale mapping after expiry/revocation | Bound TTL and invalidate on changes |
| Redirect status | 301 | Clients may cache and bypass service | 302 when ongoing control/measurement matters |
| Failure recovery | Restart component | Data may be lost or IDs reused | Tested failover, backups, and safe allocator recovery |

## 15.1 How to explain the scaling sequence

1. **Start with one application service and one relational primary.** This is easier to build and reason about.
2. **Make the code unique.** Use a safe allocator or random code plus a unique constraint and retry.
3. **Scale application instances.** Do this when app capacity or availability needs it.
4. **Add Redis for repeated redirects.** This reduces database reads.
5. **Add read replicas if read load still exceeds primary capacity.** Handle replica lag.
6. **Scale writes only when measurements show a write bottleneck.** Tune the primary first; then consider ranges, distributed IDs, or sharding.
7. **Add stronger failure handling.** Make cache fallback, database failover, backups, and allocator recovery explicit.
8. **Shard only when necessary.** Sharding increases operational and uniqueness complexity.

This order demonstrates that each optimization solves a real limitation rather than adding technology without a reason.

---

# 16. Interview-ready summary

> I would start with a stateless application behind a load balancer and a relational database as the source of truth. The service creates a unique short code, stores the mapping, and redirects visitors through an indexed lookup. I would first compare truncated hashes, random codes, and unique numeric IDs encoded with Base62. For random codes, I would use a database unique constraint and bounded retries. For counter-based IDs, I would explain the Redis counter's failure and recovery risks, then consider disjoint ranges or a Snowflake-style generator if write scale requires it.
>
> Since redirects usually outnumber creates, I would add Redis caching first and measure the remaining database load. Read replicas can increase read capacity, but I would account for replication lag so a newly created link is not incorrectly reported as missing. I would define what happens when the application, cache, database, or ID allocator fails, and keep backups for recovery. I would add sharding or separate read/write services only when measurements justify the extra complexity.

---

# 17. Quick revision checklist

```text
Requirements
  -> Create short URL, redirect, uniqueness, optional expiry

Data model
  -> short_code UNIQUE, indexed lookup, database is source of truth

Hash
  -> Full SHA-256 is too long; truncation can collide

Random code
  -> Instances can generate the same code; UNIQUE constraint + retry
  -> A single instance can also repeat a random code

Global counter
  -> Unique IDs if allocation is correct
  -> Redis INCR is atomic, but atomic does not mean durable

Counter recovery
  -> Do not reset to an unverified lower value
  -> Recover safely, reserve ranges, or use distributed IDs

Ranges
  -> Fewer Redis calls; gaps are okay; overlapping/reused IDs are not

Snowflake-style IDs
  -> Timestamp + worker ID + sequence
  -> Must handle worker uniqueness, clock rollback, and sequence limits

Scale reads
  -> Indexed lookup -> Redis cache -> read replicas if needed

Scale writes
  -> Start with one primary; tune before sharding
  -> ID generation must remain safe across instances and shards

Replica lag
  -> A recent mapping may not be visible on a replica immediately
  -> Use cache population or primary/read-after-write routing

Reliability
  -> Define fallback for each failed dependency
  -> Replication is not a backup; test restore

Caching
  -> Cache mapping + status/expiry
  -> TTL must not outlive link expiry
  -> Handle stampedes and hot keys

Trade-offs
  -> Start simple, measure, then optimize
```

## The most important principles

1. **Base62 encodes an ID; it does not make a duplicate ID unique.**
2. **A database unique constraint protects against duplicate stored short codes.**
3. **Atomic counter updates do not automatically guarantee safe recovery after data loss.**
4. **Unused IDs are acceptable; reused IDs are dangerous.**
5. **Read replicas improve read capacity but can lag behind writes.**
6. **The cache speeds up reads; the database remains the source of truth.**
7. **Add complexity only when a requirement or measured bottleneck justifies it.**
