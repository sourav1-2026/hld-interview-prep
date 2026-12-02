# URL Shortener --- Interview-Ready HLD Master Notes

> **Purpose:** One-stop revision notes for a URL shortener interview.
> The notes consolidate the supplied blog, video transcript, requested
> HLD template, and doubts. They preserve the useful ideas from the
> sources while correcting arithmetic and technical misconceptions where
> necessary.
>
> **Core design choice used in this document:** Use a **unique numeric
> ID + Base62 encoding** for generated short codes, a relational
> database as the source of truth, a cache for hot redirects, and a
> stateless horizontally scalable application tier. Use a database
> uniqueness constraint as the final guardrail. Other approaches and
> their trade-offs are explained below.

------------------------------------------------------------------------

## 0. The 60-second answer

A URL shortener accepts a long URL, creates a compact code such as
`aZ81kLm`, stores the mapping `short_code → long_url`, and redirects
visitors who open the short link.

The system is **read-heavy**: creating a link is relatively infrequent,
while a popular link can be clicked millions of times. Therefore:

-   Keep URL creation simple and ensure each generated code is unique.
-   Keep redirect reads fast with a cache and an indexed database
    lookup.
-   Keep application instances stateless so they can scale horizontally.
-   Separate read and write services only when their traffic or
    operational needs justify doing so.
-   Choose a code-generation strategy deliberately: counter + Base62
    avoids random-hash collisions, but requires a reliable way to
    allocate unique IDs.
-   Use `302 Found` when the service needs to retain control over
    redirects, link expiry, or click measurement.
    `301 Moved Permanently` can be cached by browsers and reduce future
    requests reaching the service.
-   Treat expiration, cache invalidation, database uniqueness, and
    failure handling as part of the design---not as afterthoughts.

### Interview flow

``` text
Clarify requirements
        ↓
Define scope and assumptions
        ↓
Non-functional requirements
        ↓
Back-of-the-envelope estimates
        ↓
APIs and core entities
        ↓
High-level architecture
        ↓
Data model
        ↓
Short-code generation + redirect path
        ↓
Scaling, reliability, concurrency
        ↓
Caching, security, observability
        ↓
Bottlenecks and trade-offs
```

------------------------------------------------------------------------

# 1. Clarify requirements

Start by asking questions that change the architecture. Do not spend the
interview on every possible feature.

## 1.1 Functional requirements

**Core requirements**

1.  A user submits a long URL and receives a short URL.
2.  A visitor opens a short URL and is redirected to the original URL.
3.  Generated short codes must be unique.
4.  If expiration is in scope, expired links must no longer redirect.

**Optional requirements to clarify**

-   Can users choose a custom alias, e.g. `/my-sale`?
-   Can a link have an expiration date?
-   Should the same long URL submitted twice return the same short code,
    or should every creation produce a distinct short link?
-   Is authentication/account ownership required?
-   Are click analytics required?
-   Can users edit or delete links?
-   Are links global or tenant-specific?
-   Are custom aliases case-sensitive?
-   What should happen for an unknown or expired code?

**Out of scope for the baseline design:** accounts, detailed analytics,
abuse detection, editing/deletion, unless the interviewer asks for them.
Mention them as extensions rather than designing them prematurely.

## 1.2 The duplicate-long-URL decision

This is a key clarification---not a detail to assume silently.

Suppose Alice and Bob both submit `https://example.com/product/123`.

  -----------------------------------------------------------------------
  Policy            Behaviour         Benefits          Costs
  ----------------- ----------------- ----------------- -----------------
  Global            Both get the same Less storage;     Harder to support
  deduplication     short code        repeated input    independent
                                      can reuse a       expiry,
                                      mapping           ownership,
                                                        analytics,
                                                        campaign
                                                        attribution, or
                                                        revocation

  One short link    Alice gets `A1`,  Independent       More rows and
  per creation      Bob gets `B2`,    links, expiry,    codes are used
                    both map to the   ownership and     
                    same long URL     analytics         

  Deduplicate       Same owner may    Middle ground     Requires
  within an         reuse a link;                       ownership-aware
  owner/tenant      different owners                    lookup and a
                    can get separate                    clearly defined
                    links                               uniqueness rule
  -----------------------------------------------------------------------

**Recommended interview default:** Do not deduplicate automatically
unless the requirement asks for it. Separate short links are often
useful because each can have its own expiration, creator, and analytics.
If the interviewer explicitly requires "same long URL always maps to the
same short URL," add a uniqueness constraint and handle concurrent
creation atomically.

Important distinction: "Each short code maps to exactly one long URL"
means **short code → one destination**. It does not mean every long URL
must have only one short code.

## 1.3 Non-functional requirements (NFRs)

Use measurable targets when possible. Example targets from the supplied
blog are illustrative, not universal guarantees.

-   **Uniqueness:** no two active mappings can claim the same short
    code.
-   **Latency:** redirects should be fast; an example target is under
    100 ms at the service level.
-   **Availability:** target such as 99.99%, depending on business
    needs.
-   **Scale:** example workload of 100M daily active users and up to 1B
    or more stored links.
-   **Read-heavy workload:** clicks substantially outnumber link
    creations.
-   **Durability:** once a creation succeeds, its mapping should not be
    lost.
-   **Expiration correctness:** an expired link should not redirect
    merely because an old cache entry remains.
-   **Security:** validate inputs, prevent abuse, and avoid turning the
    service into an unrestricted phishing/open-redirect platform.

**Priority framing:** The supplied blog prioritizes availability over
strong consistency for redirects. However, code creation still needs
uniqueness and durable mapping semantics. Explain consistency separately
for each operation rather than declaring the entire system "eventually
consistent."

------------------------------------------------------------------------

# 2. Define the scope

## In scope

-   Create a short link.
-   Redirect a short link.
-   Generate unique codes.
-   Persist mappings.
-   Support optional alias and expiry if agreed.
-   Cache frequently requested mappings.
-   Scale the read path and maintain availability.

## Out of scope unless requested

-   Full account management and permissions.
-   Detailed click analytics and dashboards.
-   Malware/phishing classification.
-   Bulk link creation.
-   Custom domains and link editing.
-   Multi-region active-active writes.

A good interview phrase:

> "I'll first design creation and redirection, then address unique code
> generation and the read-heavy workload. I'll keep analytics and
> account management out of scope unless you'd like me to include them."

------------------------------------------------------------------------

# 3. Back-of-the-envelope estimation

Estimates establish the likely bottleneck. State assumptions and let the
interviewer change them.

## 3.1 Example workload

Assume:

-   100M new short links/day for one example calculation.
-   10:1 read-to-write ratio for a second example.
-   10 years of retention.
-   Average original URL size around 100 bytes as a simplifying
    assumption.

### Write QPS

\[ `\text{Write QPS}`{=tex} =
`\frac{\text{writes per day}}{86,400}`{=tex} \]

For 100M new links/day:

\[ `\frac{100,000,000}{86,400}`{=tex} `\approx 1`{=tex},157
`\text{ writes/sec}`{=tex} \]

This is an average. Peak traffic can be several times higher, so
capacity planning should include a peak multiplier.

### Read QPS

If reads are 10 times writes:

\[ `\text{Read QPS}`{=tex} `\approx 10`{=tex} `\times 1`{=tex},157 =
11,570 \]

A viral link can produce a highly uneven distribution: most links are
cold, while a few are extremely hot. The average alone does not size the
cache or protect the database from hot keys.

The supplied video uses a different hypothetical split (e.g. 10K writes
and 90K reads in a chosen interval). That is fine as an illustration,
but keep the interval and units explicit. Do not mix "per day," "per
second," and arbitrary example totals.

### Stored mappings over time

At 100M new links/day:

\[ 100M `\times 365`{=tex} `\approx `{=tex}36.5B
`\text{ links/year}`{=tex} \]

\[ 36.5B `\times 10`{=tex} `\approx `{=tex}365B
`\text{ links/10 years}`{=tex} \]

This is a much larger assumption than a system capped at 1B stored URLs.
These are **different workload scenarios**. Ask the interviewer which
target to use; do not combine them as if they were the same requirement.

## 3.2 How many Base62 characters?

Base62 uses 62 symbols:

`0–9`, `a–z`, `A–Z`

With fixed-length codes of length (k), the number of possible codes is:

\[ 62\^k \]

    Length   Approximate code space
  -------- ------------------------
         3                  238,328
         5              916 million
         6             56.8 billion
         7            3.52 trillion
         8             218 trillion

So:

-   7 characters can represent about **3.52 trillion** distinct values.
-   8 characters can represent about **218 trillion** distinct values.
-   Seven characters are enough for 365B IDs in a pure capacity
    calculation, but leave less headroom than eight.
-   Eight characters are not a magic collision-prevention rule. Capacity
    and collision behaviour depend on how codes are generated.
-   A counter encoded in Base62 does not collide until the ID space is
    exhausted, assuming IDs are unique and encoding is deterministic.
-   Random or truncated-hash codes can collide even when the theoretical
    code space is large.

**Important correction to the video:** (62\^7) is approximately 3.52
trillion---not 30 billion. Always verify the arithmetic rather than
memorizing a spoken estimate.

## 3.3 Storage estimate

A rough row estimate from the blog:

-   Short code: roughly 8 bytes if it is 8 ASCII characters.
-   Long URL: assume 100 bytes for an example; real URLs vary.
-   Creation timestamp: roughly 8 bytes.
-   Expiration timestamp: roughly 8 bytes if present.
-   Creator ID and metadata: additional bytes.
-   Custom alias: only include a separate alias field if the schema
    actually stores it separately from the code.

The blog rounds the logical record to around **500 bytes per mapping**
to leave room for metadata. This is a rough planning estimate, not a
database storage guarantee.

At that assumption:

\[ 1B `\times 500`{=tex} `\text{ bytes}`{=tex} `\approx 500`{=tex}
`\text{ GB}`{=tex} \]

Actual disk usage is higher due to indexes, row/page overhead,
replication, backups, and database-specific storage structures. For 365B
rows, the same assumption implies roughly 182.5 TB before those extras.
The retention and creation-rate assumptions therefore matter enormously.

**Interview method:** estimate logical data first, then mention indexes,
replication, backups, and overhead. Avoid pretending the estimate is
exact.

------------------------------------------------------------------------

# 4. APIs and core entities

## 4.1 Create a short URL

``` http
POST /api/v1/urls
Content-Type: application/json

{
  "long_url": "https://example.com/a/very/long/path",
  "custom_alias": "optional-alias",
  "expiration_date": "optional ISO-8601 timestamp"
}
```

Example response:

``` http
201 Created
Content-Type: application/json

{
  "short_url": "https://short.ly/aZ81kLm",
  "short_code": "aZ81kLm"
}
```

Why `POST`? The request creates a new mapping and may allocate a new
identifier. `POST` is the natural REST choice.

Validation should include URL syntax, permitted schemes (`https` and
perhaps `http`), maximum input length, alias syntax, reserved aliases,
and expiry rules.

## 4.2 Redirect

``` http
GET /{short_code}
```

For a valid mapping, return a redirect with the destination in the
`Location` header.

``` http
HTTP/1.1 302 Found
Location: https://example.com/a/very/long/path
```

The browser follows the redirect. The endpoint does not normally need a
request body.

Possible outcomes:

-   `302 Found`: temporary redirect; usually preferred when the service
    should retain control over future visits.
-   `301 Moved Permanently`: permanent redirect; clients/browsers may
    cache it and bypass the shortener on later visits.
-   `404 Not Found`: code does not exist.
-   `410 Gone`: code existed but has expired or has intentionally been
    removed, if the service distinguishes that case.
-   `400 Bad Request`: malformed request/code format, if appropriate.

## 4.3 Core entities

-   **URL mapping:** short code, long URL, creation time, optional
    expiry, optional creator/tenant.
-   **User/owner:** only if ownership, permissions, or per-user policies
    are in scope.
-   **Click event:** only if analytics are in scope; it can be written
    asynchronously rather than blocking redirects.

------------------------------------------------------------------------

# 5. High-level architecture

## 5.1 Baseline design

``` mermaid
flowchart TD
    C[Browser / Client] --> LB[Load Balancer]
    LB --> API[Stateless Application Instances]
    API --> DB[(Relational Database)]
    API --> CACHE[(Redis Cache)]
```

The application handles creation and redirects. The database is the
durable source of truth. Redis accelerates frequent redirect lookups.

## 5.2 Scaled read/write design

``` mermaid
flowchart TD
    C[Browser / Client] --> LB[Load Balancer]
    LB --> R[Read / Redirect Service]
    LB --> W[Write / Shorten Service]
    R --> RC[(Redis Cache)]
    R --> DB[(URL Mapping Database)]
    W --> ID[Unique ID Allocator]
    W --> DB
    ID --> COUNTER[(Atomic Counter or ID Service)]
```

This separation is a scaling option, not a mandatory starting point.
Begin with one service and split only when read/write loads,
deployments, or team boundaries justify the extra complexity.

### Why separate read and write services?

-   Reads are much more frequent and benefit from aggressive caching.
-   Read and write capacity can be scaled independently.
-   The redirect path can be optimized for latency.
-   Write-side ID allocation and validation can be tuned independently.

Costs: extra services, routing/configuration, deployment complexity,
more monitoring, and potentially more network hops. For a modest
workload, a single stateless service may be enough.

### Load balancer vs API gateway

-   A **load balancer** distributes traffic across healthy instances of
    a service.
-   An **API gateway** provides API-level routing and often central
    authentication, quotas, request policies, and other cross-cutting
    concerns.
-   If there is one service and straightforward routing, a load balancer
    can be sufficient. A gateway may still be used for platform-wide
    policies, but is not required solely because the system has multiple
    instances.

------------------------------------------------------------------------

# 6. Data model

A simple relational schema is a good baseline because the mapping is
structured and uniqueness constraints are valuable.

``` sql
CREATE TABLE url_mapping (
    id              BIGINT PRIMARY KEY,
    short_code      VARCHAR(32) NOT NULL UNIQUE,
    long_url        TEXT NOT NULL,
    created_at      TIMESTAMP NOT NULL,
    expires_at      TIMESTAMP NULL,
    created_by      VARCHAR(128) NULL
);

CREATE INDEX idx_url_mapping_expires_at
    ON url_mapping (expires_at);
```

Potential additions:

-   `created_by` / `tenant_id` for ownership.
-   `status` if links can be disabled.
-   A unique constraint on `(tenant_id, long_url)` only if the product
    requires tenant-scoped deduplication.
-   A unique index on `long_url` only if global deduplication is
    explicitly required.

### Why a relational database?

-   The mapping is structured.
-   A unique constraint on `short_code` provides a strong correctness
    guarantee.
-   Indexed lookups by `short_code` are efficient.
-   Transactions make it easier to atomically check/insert mappings and
    support optional deduplication.
-   With a cache and moderate write rate, PostgreSQL or MySQL is a
    sensible first choice.

### Is NoSQL also possible?

Yes. DynamoDB or another key-value store can work well when the primary
access pattern is `short_code → long_url` and the system needs managed
horizontal scaling. The application must still enforce uniqueness
correctly; a conditional write or equivalent is required.

Do not claim "structured data always means SQL" or "NoSQL is always
better for scale." Choose based on access patterns, consistency,
operational constraints, and the team's experience.

### Indexing

The redirect path should use an index on `short_code`; it must not scan
every mapping. A unique index both speeds lookups and enforces
uniqueness.

------------------------------------------------------------------------

# 7. Deep dive: generating a short code

This is the central design decision. Compare the strategies and explain
why the chosen approach fits the requirements.

## 7.1 Strategy A --- Hash the long URL (SHA-256, MD5, etc.)

### What is SHA-256?

SHA-256 is a cryptographic hash function. It accepts input data and
produces a fixed-size **256-bit digest**.

-   256 bits = 32 bytes.
-   Written as hexadecimal, the digest is 64 hex characters (each hex
    character represents 4 bits).
-   It is deterministic: the same input produces the same digest.
-   It is designed to make it computationally infeasible to recover the
    original input from the digest and to make finding collisions
    difficult. It does **not** make collisions mathematically
    impossible.

Simplified example:

``` text
Input URL:  https://example.com/article
SHA-256:    [a fixed 256-bit digest, commonly displayed as 64 hex characters]
```

The actual digest depends on the exact bytes of the input. Changing one
character changes the digest dramatically.

### Why hash the URL?

-   Deterministic: the same exact input URL produces the same digest.
-   No global counter is needed just to compute the digest.
-   It can support deduplication if the product wants the same
    normalized URL to resolve to the same code.

### Why not use the full SHA-256 digest as the short code?

A full digest is 256 bits, typically 64 characters in hexadecimal. That
is too long for the goal of a short URL. Encoding the full 256-bit value
in Base62 still needs roughly 43 characters, so it does not produce a
7--8 character code.

### Why not just keep the first 7 or 8 characters?

Truncation discards information. Two different full hashes can share the
same prefix, producing the same short code. SHA-256's collision
resistance does not make a truncated prefix collision-free.

### Random hash-code collisions

If the code space has (S) possible codes and (n) codes are already
allocated, a uniformly random next code has approximately:

\[ P(`\text{next code collides}`{=tex}) = `\frac{n}{S}`{=tex} \]

This is the probability for the **next draw**, assuming the (n) existing
codes are distinct and the candidate is uniform. The probability that at
least one collision has occurred across many generated random codes is a
different quantity (the birthday effect) and grows faster than people
often expect.

For a code space of (62\^7), each random candidate has a collision
probability of roughly (n/62\^7) after (n) codes have been allocated.
The probability rises as the database grows.

### Collision handling

1.  Generate candidate code.
2.  Attempt to insert it into the database.
3.  If the `UNIQUE(short_code)` constraint rejects it, generate another
    candidate.
4.  Retry a bounded number of times (e.g. 3--5), then use a fallback or
    return a controlled error.
5.  Record retries and collision rates.

A random salt/nonce can be included before hashing to generate a
different candidate. It still does not eliminate collisions; the
database constraint is the final protection.

### Problems with hash-based codes

-   Truncation can collide.
-   Insert-time uniqueness checks and retries add complexity and
    latency.
-   Hashing the same URL gives the same result, which may conflict with
    per-user expiry or analytics.
-   Hashing a URL is not a security mechanism or access-control policy.
-   If the hash is deterministic, an attacker may be able to predict
    codes for known URLs.

**Best fit:** when deterministic deduplication is a requirement and
collision handling is acceptable, or when the code is derived from a
separate unique identifier. Do not claim that SHA-256 truncated to 7
characters guarantees uniqueness.

## 7.2 Strategy B --- Random code generation

Generate a random 7--8 character code from the Base62 alphabet.

**Pros** - No centralized counter on the hot write path. - Codes are
less predictable than sequential IDs if generated with a
cryptographically secure random generator. - Simple to implement.

**Cons** - Collisions are possible. - Requires a unique constraint and
retry logic. - Code-space capacity and birthday collisions must be
considered. - A normal pseudo-random generator should not be assumed to
provide cryptographic unpredictability; use a cryptographically secure
generator if unpredictability is a security requirement.

Random codes can be a valid design. They are not inherently wrong; they
trade coordination for probabilistic collision handling.

## 7.3 Strategy C --- Unique numeric ID + Base62 (recommended baseline)

This is the simplest approach to explain when the main requirement is a
compact unique code.

1.  Allocate a unique numeric ID.
2.  Convert the integer to Base62.
3.  Store the resulting code with the long URL.
4.  Redirect by looking up that code.

Base62 is an **encoding**, not a hash. If the input IDs are unique and
the conversion is correct, the resulting codes are unique.

Example alphabet:

``` text
0–9 → values 0–9
a–z → values 10–35
A–Z → values 36–61
```

A numeric ID is converted to base 62 by repeated division by 62; the
remainders map to characters. The output length grows as the ID grows.
Small IDs may produce very short codes; a production implementation may
left-pad or use an offset if fixed length is required.

### Why not Base64?

-   Base62 uses only URL-friendly alphanumeric characters.
-   Standard Base64 includes `+`, `/`, and often `=` padding, which can
    complicate URL paths, escaping, and routing.
-   Base64url is a valid alternative if implemented consistently, but
    Base62 is a common simple choice for short URL codes.
-   "Base64" and "Base62" are not the same thing; the number in the name
    refers to the alphabet size.

### How many characters after Base62 conversion?

The length is determined by the integer's magnitude, not automatically
fixed at 7 or 8. A 64-bit ID can need up to 11 Base62 characters. If the
design requires exactly 7 or 8 characters, the allocated ID range must
fit within (62\^7) or (62\^8), or the code must use another scheme.

### Why this avoids collisions

Base62 encoding is one-to-one over integers: two different integer IDs
produce different encodings. The hard part is ensuring that the ID
allocator never assigns the same ID twice. That is a
coordination/durability problem, not a Base62 problem.

## 7.4 Strategy comparison

  -------------------------------------------------------------------------------------
  Strategy                Uniqueness          Main cost         Good fit
  ----------------------- ------------------- ----------------- -----------------------
  Truncated SHA-256       Not guaranteed      Collision         Deterministic candidate
                                              checks/retries    generation;
                                                                deduplication when
                                                                desired

  Random Base62 code      Not guaranteed      Collision         Unpredictable-looking
                                              checks/retries    codes; no central
                                                                counter

  Global atomic counter + Guaranteed if       Shared allocator  Straightforward
  Base62                  counter allocation  dependency        uniqueness and compact
                          is correct                            codes

  Preallocated disjoint   Unique if ranges    Range management; High write scale with
  ID ranges               never overlap       gaps              fewer allocator calls

  Distributed ID          Unique if worker    More complex ID   Large distributed or
  generator               IDs/time/sequence   format and        multi-region systems
  (e.g. Snowflake-like)   are managed         operations        
                          correctly                             
  -------------------------------------------------------------------------------------

**Recommended baseline:** unique IDs + Base62, database `UNIQUE`
constraint, and an allocator appropriate to the scale. If the
interviewer prioritizes unpredictable codes, discuss random codes or a
separate opaque identifier, plus rate limiting and abuse controls.

------------------------------------------------------------------------

# 8. Global counter, concurrency, and batching

## 8.1 Why use a counter?

If each newly created link gets a unique number, then encoding that
number gives a unique short code. This avoids the hash-truncation
collision problem.

Example:

``` text
Request A → ID 1000 → Base62("1000") → code A
Request B → ID 1001 → Base62("1001") → code B
Request C → ID 1002 → Base62("1002") → code C
```

The code letters above are placeholders; the actual Base62 conversion
determines the exact strings.

## 8.2 Why Redis `INCR`?

Redis supports atomic increment operations. Concurrent calls to `INCR`
on the same key return distinct values as long as the counter state is
not rolled back or reinitialized incorrectly.

``` text
Write instance 1 ─┐
Write instance 2 ─┼──> Redis INCR url_counter ──> unique IDs
Write instance 3 ─┘
```

The application does not need to implement its own thread lock around a
single Redis `INCR`. Redis performs the increment atomically.

**Important:** "Redis is single-threaded" is not the complete reason to
rely on it. The useful contract is that the individual increment
operation is atomic. Correctness still depends on persistence, failover
behaviour, and avoiding counter rollback/reuse.

## 8.3 Is a global counter a single point of failure?

Potentially, yes. If all writes require one allocator and it becomes
unavailable, link creation may stop even while redirects continue.

Mitigations:

-   Use Redis Sentinel or a managed Redis deployment with failover,
    after evaluating its durability guarantees.
-   Persist the counter appropriately and understand whether failover
    can lose recent increments.
-   Reserve ranges durably and assign each writer a non-overlapping
    range.
-   Use a database sequence or a distributed ID generator when it fits
    the workload.
-   Keep a database uniqueness constraint as a final guardrail.

A uniqueness constraint does not magically fix counter rollback. If a
restored counter reissues an ID, the insert can fail; the application
must handle the conflict and obtain a fresh ID without an unbounded
retry loop.

## 8.4 Counter batching example

Without batching, 1,000 new links may require 1,000 network round trips
to Redis:

``` text
Write instance → Redis INCR → ID 5001
Write instance → Redis INCR → ID 5002
...
```

With batching, an instance reserves a range:

``` text
Instance A asks Redis to reserve 1,000 IDs
Redis atomically advances counter from 5,000 to 6,000
Instance A owns IDs 5,001–6,000 locally
```

The next 1,000 links on instance A can allocate IDs locally, without a
Redis call per link. When the range is exhausted, it reserves another.

Example with two instances:

-   Instance A reserves `5001–6000`.
-   Instance B reserves `6001–7000`.
-   They can generate codes concurrently without overlapping.
-   If A crashes after using only 200 IDs, the remaining 800 are wasted.
    **Gaps are acceptable; duplicates are not.**
-   Never reassign an abandoned range unless the system can prove no
    other live process can still use it.

Batching reduces allocator traffic and network latency. It does not
remove the need to reserve ranges atomically and durably.

## 8.5 Disjoint ranges and multi-region writes

A simple option is to allocate non-overlapping ranges to regions or
writers:

``` text
Region A: 1 ... 1,000,000,000
Region B: 1,000,000,001 ... 2,000,000,000
```

This avoids cross-region coordination for every ID, but requires range
ownership, monitoring for exhaustion, and safe allocation of new ranges.
A fixed range plan must be sized for expected growth; a distributed ID
generator may be more flexible.

## 8.6 Do we need optimistic or pessimistic locking?

For the counter itself, do not manually implement application-level
optimistic/pessimistic locking if you can use an atomic counter or safe
range allocator. A database sequence, Redis `INCR`, or atomic range
reservation is the appropriate primitive.

For **deduplicating the same long URL**, concurrency is a separate
problem:

-   Two requests may both check "no mapping exists" before either
    inserts.
-   A check-then-insert in application code alone is race-prone.
-   Use a unique database constraint on the deduplication key, a
    transaction/upsert, and handle the conflict by reading the winning
    row.
-   If separate links per creation are allowed, do not deduplicate at
    all.

Do not assume that a database automatically locks the right logical
condition in every isolation level. The schema constraint and
transaction strategy should express the intended invariant.

------------------------------------------------------------------------

# 9. Redirect flow and HTTP 301 vs 302

## 9.1 Redirect request flow

``` mermaid
flowchart TD
    A[Browser requests short.ly/abc123] --> B[Load balancer]
    B --> C[Read service]
    C --> D{Cache hit?}
    D -- Yes --> E[Check cached entry and expiry]
    D -- No --> F[Indexed database lookup]
    F --> G{Mapping exists?}
    G -- No --> H[404 Not Found]
    G -- Yes --> I{Expired?}
    I -- Yes --> J[410 Gone]
    I -- No --> K[Populate cache with safe TTL]
    E --> L{Valid and not expired?}
    L -- No --> F
    L -- Yes --> M[Return redirect]
    K --> M
```

Implementation detail: expiry must be checked reliably. If a cached
entry can outlive the link, the cache can redirect to a link that should
have expired. Use a TTL no later than the link's expiry and/or retain
expiry metadata and validate it on reads. For strict expiration
semantics, account for clock skew and cache invalidation races.

## 9.2 What happens with 301?

`301 Moved Permanently` tells the client that the destination is
permanent. Browsers and intermediaries may cache the redirect.

Benefits: - Subsequent visits may skip the shortener, reducing load and
latency.

Costs: - Requests may not reach the service again. - Click measurement
can be incomplete. - Changing or revoking a destination may not take
effect immediately for clients with cached redirects.

## 9.3 What happens with 302?

`302 Found` indicates a temporary redirect. It is generally a better
default when the service must retain control over the link.

Benefits: - More visits return to the shortener. - Better control over
expiration, destination changes, and analytics. - Easier to stop
redirecting a disabled/expired link, subject to client/cache behaviour
and explicit cache headers.

Costs: - More traffic reaches the service. - Cache headers still matter;
do not assume every client behaves identically.

**Decision:** choose `302` for the baseline design. Use `301` when
permanent semantics and client-side caching are desired. A redirect
status code is a product and caching decision, not merely a coding
preference.

------------------------------------------------------------------------

# 10. Scaling

## 10.1 Scale the application tier horizontally

Make application instances stateless: do not keep the only copy of a
counter or mapping in one process's memory.

``` text
                 ┌── App instance 1 ──┐
Client → LB ─────┼── App instance 2 ──┼── Shared cache / database
                 └── App instance N ──┘
```

The load balancer routes requests to healthy instances. Add instances
when CPU, concurrency, or latency indicates that the tier needs
capacity. Statelessness makes replacement and autoscaling easier.

## 10.2 Scale reads first

Redirects dominate the workload. A common path is:

1.  Check Redis for `short_code → destination + expiry`.
2.  On a miss, query the database by its indexed `short_code`.
3.  Cache the result with a safe TTL.
4.  Return a redirect.

If cache hit rate is (h), the approximate database read load becomes:

\[ `\text{DB reads}`{=tex} `\approx `{=tex}`\text{total reads}`{=tex}
`\times `{=tex}(1-h) \]

For example, at a 95% hit rate, approximately 5% of reads miss the cache
(ignoring refreshes, retries, and other DB traffic). This is an
illustration, not a promised hit rate.

## 10.3 Scale writes

The write rate may be modest relative to redirects. Start with one
database primary and a safe ID allocator. Scale only when measured
capacity or growth requires it.

Options: - Increase database capacity and connection-pool limits. - Add
replicas for read workloads, while understanding replication lag. -
Partition/shard mappings by a stable key such as `short_code` if one
database becomes a bottleneck. - Keep the unique-ID strategy compatible
with sharding. - Use range allocation or distributed IDs if allocator
throughput becomes a bottleneck.

A single PostgreSQL/MySQL instance can be a reasonable starting point
for many URL shorteners; 1B rows or 365B rows have very different
operational implications. Make the decision from workload estimates, not
from a blanket "SQL vs NoSQL" rule.

## 10.4 Read replicas and consistency

Replicas can increase read capacity, but asynchronous replication may
mean a newly created mapping is not immediately visible on a replica.

Possible approaches: - Route a newly created link's immediate read to
the primary for a short period. - Use cache population on successful
creation. - Use read-after-write routing or sticky consistency where
required. - Accept a small propagation window only if the product
requirements permit it.

For a shortener, it is usually important that a successful create
response corresponds to a durable mapping. Do not acknowledge a write
before the required durability guarantees are met.

------------------------------------------------------------------------

# 11. Reliability and fault tolerance

## 11.1 Failure cases

  -----------------------------------------------------------------------
  Failure                 Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Application instance    Some requests fail if   Health checks, load
  down                    routed to it            balancing, multiple
                                                  instances

  Redis/cache down        Redirects fall back to  Bypass cache safely,
                          DB; DB load rises       capacity planning,
                                                  timeouts, circuit
                                                  breakers

  Database down           New writes and          Replication/failover,
                          cache-miss redirects    backups, restore
                          may fail                testing

  Counter/ID allocator    New link creation may   Range allocation,
  down                    fail                    failover, durable
                                                  sequence, controlled
                                                  write failure

  Counter state rolls     Potential duplicate     Durable allocation
  back                    IDs/codes               strategy, uniqueness
                                                  constraint, conflict
                                                  recovery

  Stale cache after       Expired link may still  TTL bounded by expiry,
  expiry/deletion         redirect                invalidation, expiry
                                                  check

  Hot key                 One mapping/cache shard Cache replication,
                          can become overloaded   request coalescing,
                                                  local cache, carefully
                                                  evaluated key splitting

  Region/network failure  Higher latency or       Regional routing,
                          partial unavailability  independent ranges,
                                                  failover strategy
  -----------------------------------------------------------------------

## 11.2 Backups vs replication

-   **Replication** helps availability and failover, but can copy
    accidental deletions/corruption and may have lag.
-   **Backups** help recovery from data loss or corruption, but do not
    automatically provide instant failover.
-   A robust design often needs both, plus restore drills and defined
    RPO/RTO.

## 11.3 Do not make the counter unnecessarily synchronous

The transcript explores synchronously copying each counter update to
multiple instances. That is usually not the preferred implementation. It
creates latency and coordination overhead.

Better choices are: - One atomic allocator with appropriate
durability/failover; or - Non-overlapping ID ranges reserved safely;
or - A distributed ID generator designed for this purpose.

Do not make every application instance synchronously update every other
instance merely to preserve a global counter. Use a well-defined
allocation protocol.

## 11.4 CAP theorem: explain it accurately

CAP is about behaviour **during a network partition**: a distributed
system must make a trade-off between consistency and availability for
affected operations. It is not a universal rule that "more consistency
always means less availability" in every situation, nor is it simply a
choice between latency and availability.

For URL shortener: - Unique code allocation and durable creation require
a clear consistency guarantee. - Cached redirect reads can often
tolerate short-lived staleness if expiration and deletion semantics
permit it. - If a partition prevents safe ID allocation, the system may
reject or delay link creation rather than risk duplicate codes. -
Redirects may continue from cache during a database outage, but only
where cached data is still valid and policy permits it.

State the specific operation and failure scenario when discussing CAP.

------------------------------------------------------------------------

# 12. Caching strategy

## 12.1 What to cache

Cache a mapping such as:

``` text
Key:   url:{short_code}
Value: {long_url, expires_at, status}
TTL:   no later than the link's remaining lifetime
```

Use a consistent serialization format. Avoid caching a link beyond its
expiry. A missing key in cache does not mean the short code is invalid;
check the database.

## 12.2 Cache-aside read flow

1.  Read cache.
2.  On hit, validate the cached entry and redirect.
3.  On miss, read the database by indexed short code.
4.  If missing, return 404.
5.  If expired, return 410 (if this is the chosen contract).
6.  Otherwise populate cache with a TTL no longer than the remaining
    link lifetime.
7.  Redirect.

## 12.3 Cache invalidation and expiry

If a URL expires at time (T_e), and the current time is (T_n):

\[ `\text{cache TTL}`{=tex} `\leq `{=tex}T_e - T_n \]

If the remaining lifetime is zero or negative, do not cache it as valid.

When a link is disabled or deleted: - Delete its cache key. - Use short
enough TTLs as a backstop. - If strict immediate revocation is required,
validate status/expiry more carefully; asynchronous invalidation alone
can have a race window.

For links without an expiry, choose a normal cache TTL and evict
according to the cache policy.

## 12.4 Hot links

A viral link can receive a disproportionate number of reads.

Possible mitigations: - Redis cache for shared hot mappings. - Small
in-process cache with a very short TTL for frequently used mappings. -
Request coalescing so many simultaneous misses trigger one database
load. - Replicate/cache hot entries across nodes if the cache
architecture supports it. - Rate-limit abusive traffic.

A local cache can reduce network hops, but invalidation becomes harder.
A very short local TTL (for example, 5 seconds) is only an illustrative
trade-off, not a universal recommendation.

## 12.5 Cache stampede

If a hot key expires, many requests may miss simultaneously and hit the
database.

Mitigations: - Per-key request coalescing/single-flight. - Short-lived
refresh locks such as `SET key value NX EX ...`, with correct lock
ownership and timeout handling. - TTL jitter to spread expiration
times. - Refresh popular entries before expiry. - Serve stale data only
if product semantics allow it; do not serve stale entries that violate
expiry or revocation rules.

## 12.6 Cache eviction

If memory is limited, policies such as LRU or LFU can evict less useful
entries. The correct choice depends on workload and Redis configuration.
Cache eviction is not a correctness mechanism: the database remains the
source of truth.

------------------------------------------------------------------------

# 13. Security

Security is more than making codes hard to guess.

-   Accept only permitted URL schemes, usually `http` and `https`.
-   Validate and bound URL length.
-   Reject malformed or reserved aliases.
-   Prevent aliases from colliding with generated codes. One option is
    separate namespaces; another is a character/prefix policy that the
    alias validator enforces.
-   Rate-limit link creation and redirect abuse.
-   Detect phishing/malware where required; this was out of scope in the
    baseline source.
-   Protect admin endpoints and ownership operations with
    authentication/authorization.
-   Avoid leaking sequential IDs if predictability is a concern.
    Opaque/random codes can help, but do not replace access control.
-   Prevent SSRF if any backend process fetches or previews submitted
    URLs. A basic shortener should not fetch arbitrary URLs unless it
    has a clear need and safeguards.
-   Log safely; URLs can contain tokens or personal data in query
    parameters.
-   Use HTTPS for the short domain and secure operational access to the
    database/cache.

------------------------------------------------------------------------

# 14. Observability

Measure both the redirect path and creation path.

## Metrics

-   Request rate, latency percentiles (p50/p95/p99), and error rate for
    create and redirect.
-   Cache hit/miss ratio, eviction count, memory usage, hot-key
    indicators.
-   Database query latency, connection pool saturation, slow queries,
    replica lag.
-   ID allocator latency, failures, reserved-range utilization, range
    exhaustion.
-   Unique-constraint conflicts and code-generation retries.
-   Expired-link responses and cache entries that outlive expected
    expiry.
-   Availability by region and dependency.

## Logs and traces

-   Correlation/request ID.
-   Operation, status, latency, and dependency timings.
-   Short code or a safe hash of it where appropriate; avoid logging
    sensitive URL query strings unnecessarily.
-   Trace cache miss → database lookup → redirect.
-   Alert on rising p99 latency, cache outage, allocator failures, DB
    saturation, and unexpected conflict spikes.

------------------------------------------------------------------------

# 15. Bottlenecks and trade-offs

  ------------------------------------------------------------------------------------
  Decision          Option A          Option B             How to justify
  ----------------- ----------------- -------------------- ---------------------------
  Code generation   Truncated hash    Unique ID + Base62   Hash is deterministic but
                                                           can collide after
                                                           truncation; ID encoding is
                                                           unique if allocation is
                                                           correct

  Randomness        Random code       Counter-based code   Random codes reduce
                                                           coordination but require
                                                           collision retries; counters
                                                           avoid collisions but
                                                           require reliable allocation

  Counter traffic   One allocation    Batched ranges       Batching reduces network
                    per URL                                calls but can waste unused
                                                           IDs

  Same long URL     Deduplicate       Create separate      Dedup saves space; separate
                                      links                links support independent
                                                           ownership, expiry, and
                                                           analytics

  Redirect status   301               302                  301 may be cached and
                                                           bypass service; 302 retains
                                                           more control and improves
                                                           click visibility

  Database          Relational        Key-value/NoSQL      SQL provides
                                                           constraints/transactions;
                                                           NoSQL can scale key-value
                                                           access well; both can work

  Application       One service       Separate read/write  Start simple; split when
  topology                            services             independent scaling or
                                                           operations justify
                                                           complexity

  Cache             No cache          Redis + optional     Cache lowers DB load and
                                      local cache          latency; adds
                                                           staleness/invalidation
                                                           complexity

  Replica           Synchronous       Asynchronous         Synchronous improves
  consistency                                              read-after-write
                                                           consistency but costs
                                                           latency/availability;
                                                           asynchronous is faster but
                                                           may expose lag

  ID allocator      Central counter   Disjoint             Central counter is simple;
                                      ranges/distributed   ranges/distributed IDs
                                      IDs                  reduce coordination but add
                                                           allocation complexity

  Expiration        Database check    Cache TTL + expiry   Cache improves speed;
                    only              validation           expiry correctness must
                                                           remain intact
  ------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 16. End-to-end request flows

## 16.1 Create URL

``` text
Client
  │ POST /api/v1/urls {long_url, optional alias, optional expiry}
  ▼
Load balancer
  ▼
Write service
  ├─ Validate URL, alias, and expiry
  ├─ If deduplication is required, perform an atomic lookup/insert strategy
  ├─ Allocate a unique numeric ID
  ├─ Encode ID using Base62 (or use the validated custom alias)
  ├─ Insert mapping with UNIQUE(short_code)
  ├─ Handle unique-constraint conflict safely
  ├─ Optionally populate cache
  ▼
Return 201 Created + short URL
```

## 16.2 Redirect URL

``` text
Browser
  │ GET /{short_code}
  ▼
Load balancer
  ▼
Read service
  ├─ Read cache
  ├─ Cache hit → validate expiry/status
  └─ Cache miss → indexed DB lookup → cache valid mapping
  ▼
Unknown → 404 | Expired → 410 | Valid → 302 Location: long_url
```

## 16.3 Expiration cleanup

A background job can delete expired mappings periodically if retention
policy allows it. Cleanup is not the primary correctness mechanism:
redirect logic must still check expiry, and cache TTL must not exceed
the link's remaining lifetime.

------------------------------------------------------------------------

# 17. Senior-candidate discussion: proactively drive these deep dives

A strong candidate should identify these challenges without waiting for
the interviewer to reveal them.

## 17.1 Unique code generation at scale

Say: - "I'll use a unique ID plus Base62 to avoid collisions from
truncated hashes." - "The ID allocator must be safe across concurrent
write instances." - "I'll enforce a unique index on `short_code` as a
final correctness guard." - "If allocation becomes a bottleneck, I can
reserve disjoint ranges or use a distributed ID generator. Gaps are
acceptable; duplicate IDs are not."

Then compare this with random/hash codes and explain the collision/retry
cost.

## 17.2 Fast redirects

Say: - "Redirects dominate writes, so I'll optimize the read path." -
"The short-code lookup is indexed, and Redis caches popular mappings." -
"A 302 redirect preserves more control than 301, although it sends more
visits through the service." - "Cache TTL is bounded by expiry;
invalidation and stampede handling are required."

## 17.3 Horizontal scaling

Say: - "Application instances are stateless and sit behind a load
balancer." - "I can scale read and write capacity independently if the
workload warrants separate services." - "The shared ID allocator is the
write-path coordination point; range allocation can reduce its request
volume." - "The database is the durable source of truth, with
replication and backups for reliability."

## 17.4 Database choice

A good baseline answer is PostgreSQL or MySQL: - Simple indexed key
lookup. - Unique constraints for correctness. - Transactions if
deduplication or ownership rules are required. - Moderate write volume
after caching makes a relational database reasonable.

If the stated scale or operational requirements exceed a single
instance, discuss partitioning/sharding, replicas, or a key-value store.
Explain how uniqueness works after sharding; do not merely say "we will
shard."

## 17.5 Consistency

Distinguish: - **Code uniqueness:** must be guaranteed by the ID
allocation scheme and database constraint. - **Creation durability:** a
successful response should mean the mapping has been persisted to the
required durability level. - **Read-after-write:** a new link should
resolve promptly; replicas may lag, so route appropriately or populate
cache. - **Cache freshness:** a short stale window may be acceptable for
some changes, but expiration/revocation rules may demand stricter
checks.

## 17.6 Analytics extension

If analytics are brought into scope: - Do not make the redirect wait for
a slow analytics database write. - Emit a click event asynchronously to
a queue/stream. - Aggregate counts/geography downstream. - Expect
at-least-once delivery and make aggregation idempotent where needed. -
Analytics can be eventually consistent even when URL mapping creation is
not.

------------------------------------------------------------------------

# 18. Doubts --- direct answers

## Q1. What if different users submit the same URL?

First clarify the product rule. If every creation needs its own expiry,
owner, campaign, or click analytics, issue separate short codes. If the
system explicitly requires one canonical short code for every identical
long URL, normalize the URL according to a carefully defined policy and
enforce uniqueness on that key (globally or per tenant).

Do not casually normalize URLs by removing query parameters or changing
paths; that can change the destination's meaning. Two strings that look
similar may not be semantically equivalent.

"Deduplication trades off storage efficiency for these features" means
that reusing one row saves storage but makes independent per-link
behaviour harder. It is not universally better to deduplicate.

## Q2. Why is a random number generator not enough to guarantee uniqueness?

Randomness means a value is selected from a space; it does not mean it
cannot be selected twice. As more codes are stored, the chance that a
new random candidate is already taken rises. The system must check
uniqueness and retry, or use a strategy that allocates unique IDs.

A cryptographically secure random generator improves unpredictability,
not the mathematical guarantee of uniqueness.

## Q3. What is SHA-256 and how large is its output?

SHA-256 is a deterministic cryptographic hash function with a 256-bit
output: 32 bytes, usually shown as 64 hexadecimal characters. It maps
input bytes to a fixed-size digest. It does not encrypt the URL, and the
digest is not intended to be decoded back into the original URL.

If the digest is truncated to 7--8 characters, uniqueness is no longer
guaranteed. The short prefix can collide.

## Q4. Why Base62 rather than Base64? Why 7 or 8 characters?

Base62 uses URL-friendly alphanumeric symbols. Standard Base64 uses `+`,
`/`, and padding characters that can be awkward in URL paths; Base64url
is an alternative. Base62 is a convenient convention, not a law.

Length is selected from the required number of codes: - 7 characters:
(62\^7 `\approx 3.52`{=tex}) trillion combinations. - 8 characters:
(62\^8 `\approx 218`{=tex}) trillion combinations.

For counter + Base62, these values describe how many different IDs fit
into a fixed-length code space. For random codes, collisions are
possible before the space is full. The actual Base62 output length is
variable unless the system enforces fixed length.

## Q5. What are the challenges with SHA-256-based short URLs?

A full SHA-256 digest is too long. Truncating it to make a short code
discards information and allows collisions. On collision, the system
needs a database uniqueness check, retries, and a policy for failure.
Hashing the same input is deterministic, which may be undesirable when
each creation should have independent metadata. A hash alone also does
not prevent guessing or abuse.

## Q6. How does a counter solve the collision problem?

Each request receives a distinct integer ID from a correct allocator.
Base62 is a one-to-one encoding of that integer, so different IDs yield
different codes. The guarantee comes from **unique ID allocation**, not
from Base62 itself. A unique database constraint protects against bugs
and allocator failures.

## Q7. What happens when the response is 301 or 302?

-   **301:** permanent redirect; clients may cache it, reducing future
    traffic to the shortener but making later changes/revocation and
    click measurement less reliable.
-   **302:** temporary redirect; usually better when the shortener
    should remain in the redirect path. It increases service traffic and
    still requires sensible cache headers.

For a service with expiration and possible destination changes, start
with 302 unless requirements say otherwise.

## Q8. How are the byte estimates calculated?

They are rough assumptions based on representation: - 8 ASCII code
characters ≈ 8 bytes in UTF-8. - A 100-character ASCII URL ≈ 100 bytes,
but non-ASCII characters and percent-encoding can change the size. - A
64-bit timestamp is 8 bytes in a binary representation; database storage
may use more depending on type and row format. - The actual row also has
metadata and storage overhead. - Indexes, replication, backups, page
fill, and database encoding add space.

The blog's \~500 bytes per mapping is a rounded planning estimate, not a
precise physical row size.

## Q9. Why is an extra Redis request "not a big deal," and how does batching help?

A single Redis network round trip is often acceptable at moderate write
rates, but it still contributes latency and load. With 1,000 URL
creations, one `INCR` per URL means 1,000 calls. Reserving a block of
1,000 IDs means one range-reservation call, followed by local ID
allocation until the block is exhausted.

Trade-off: batching reduces calls but can leave unused IDs after a
crash. Gaps are fine as long as ranges never overlap and IDs are not
reused.

## Q10. What should a senior candidate justify?

1.  Why the code-generation scheme fits uniqueness, shortness, and
    operational needs.
2.  How it behaves under concurrent writes and allocator failure.
3.  Why the read path needs caching and an indexed lookup.
4.  Why 302 is a sensible default and when 301 might be preferable.
5.  Why the selected database fits the access pattern and consistency
    needs.
6.  How read/write separation changes independent scaling.
7.  How expiry and cache invalidation remain correct.
8.  What happens during database, cache, allocator, or region failure.
9.  Which metrics would reveal a hot key, collision spike, or capacity
    bottleneck.
10. Which requirements are relaxed to improve availability, and why.

------------------------------------------------------------------------

# 19. Common interview mistakes to avoid

-   Saying SHA-256 is "always unique." It is collision-resistant, not
    collision-free.
-   Saying Base62 prevents collisions even when the input IDs collide.
-   Confusing Base62 encoding with hashing.
-   Saying 7 characters provide 30 billion combinations; the correct
    value is about 3.52 trillion.
-   Claiming 301 and 302 behave identically for caching.
-   Assuming GET requests should carry a body for the short code.
-   Assuming a database lookup without an index is acceptable at
    billion-row scale.
-   Using application locks for a problem that an atomic allocator or
    database constraint can solve.
-   Synchronously replicating every counter update to every application
    instance without explaining the latency cost.
-   Treating CAP as a universal consistency-versus-latency rule.
-   Assuming cache TTL alone is sufficient for strict expiration or
    immediate revocation.
-   Sharding before estimating the workload and identifying the actual
    bottleneck.
-   Overdesigning a junior-level question with unnecessary microservices
    before the core flow works.
-   Ignoring the duplicate-URL policy and then discovering that the
    schema cannot support the required behaviour.

------------------------------------------------------------------------

# 20. Final revision checklist

Before finishing the interview answer, confirm that you can explain:

-   [ ] Functional requirements, out-of-scope features, and the
    duplicate-URL policy.
-   [ ] NFRs: uniqueness, redirect latency, availability, durability,
    scale, expiry correctness.
-   [ ] Write/read QPS and retention-based storage estimates with
    explicit units.
-   [ ] Why 7 and 8 Base62 characters have different capacities.
-   [ ] POST creation and GET redirect APIs.
-   [ ] Why a relational database is a reasonable baseline and why
    `short_code` needs a unique index.
-   [ ] SHA-256 output size, why truncation can collide, and why a hash
    is not reversible encryption.
-   [ ] Why unique ID + Base62 is collision-free only when ID allocation
    is correct.
-   [ ] Redis `INCR`, counter failure modes, batching, disjoint ranges,
    and acceptable gaps.
-   [ ] Redirect cache flow, cache misses, hot keys, stampedes, expiry
    and invalidation.
-   [ ] 301 versus 302 and their effects on cache behaviour and
    analytics.
-   [ ] Horizontal scaling, read/write separation, replicas, and when
    sharding is justified.
-   [ ] Failure handling for the app tier, Redis, database, and ID
    allocator.
-   [ ] Security, metrics, logs, and the main design trade-offs.

## The final design in one sentence

**Use stateless application instances behind a load balancer, a durable
indexed mapping store with a unique short-code constraint, a unique ID
allocator encoded with Base62, and a Redis cache for hot redirects;
scale the read/write paths independently when measurements justify it,
and explicitly handle expiry, allocator failover, and cache
consistency.**
