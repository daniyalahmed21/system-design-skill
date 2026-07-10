# Building Blocks — The Reusable Primitives

These are the parts you assemble systems from. For each: what it is, the mechanics, the parameters/
variants, and — the part people skip — *when it's justified and what it costs you.* Match each to a
named bottleneck (right-sizing rule); never add one on spec.

---

## Load balancing

Distributes incoming traffic across a pool of servers. Removes the web-tier SPOF and enables
horizontal scaling. Clients hit the LB's **public IP**; the LB forwards over **private IPs**.

- **L4 (transport)**: routes on IP/port; fast, protocol-agnostic, no payload inspection.
- **L7 (application)**: routes on HTTP content (path, host, headers, cookies); enables path-based
  routing, SSL termination, sticky sessions. More work per request, far more flexible.
- **Algorithms**: round-robin, weighted round-robin, least-connections, IP-hash (for stickiness),
  latency-based.
- **Health checks**: the LB polls backends and removes unhealthy ones — this is what makes failover
  automatic.

**Cost/trade-off:** the LB itself must not become a SPOF — run it redundantly (active-passive with a
floating IP, or a managed LB across AZs). Prefer statelessness in the backends so any LB algorithm works.

---

## Caching

An in-memory store (Redis, Memcached) for frequently read, expensive-to-compute, rarely-changed data.

**Patterns:**
- **Cache-aside (lazy loading)** — app checks cache; miss → read DB, populate cache, return. Most
  common. Cache only holds what's been requested. Stale until TTL/invalidation.
- **Read-through** — cache library fetches from DB on miss transparently.
- **Write-through** — write to cache and DB synchronously; cache always fresh, writes slower.
- **Write-back (write-behind)** — write to cache, flush to DB async; fast writes, risk of loss on
  cache failure.

**Parameters & hazards:**
- **TTL / expiration**: too short → constant reloads; too long → stale data. Tune per data type.
- **Eviction** when full: **LRU** (least recently used — the common default), **LFU** (least
  frequently used), **FIFO**.
- **Consistency**: cache + DB writes are not atomic. On update, either write-through or
  **invalidate** the key. Cross-region cache consistency is genuinely hard — prefer invalidation and
  accept brief staleness where the domain allows it.
- **SPOF**: one cache node is a SPOF and a cold-start risk. Run several; replicate hot data.
- **Hot key**: one extremely popular key saturates a single cache node → replicate it, or add a small
  local/in-process cache in front.
- **Thundering herd / cache stampede**: a popular key expires and thousands of concurrent misses hit
  the DB at once → mitigate with a mutex/single-flight on repopulation, staggered/jittered TTLs, or
  serving stale-while-revalidate.

**When justified:** a *measured* repeated-read hotspot. A cache is not free speed — it's a second
source of truth you now have to keep honest.

---

## CDN

Geographically distributed edge servers caching static/heavy content near users (~30ms edge vs ~120ms
origin). Miss → fetch from origin, cache with TTL, serve edge hits until expiry. Manage: **cost**
(billed on transfer — don't push cold assets), **invalidation** (API purge or versioned URLs
`?v=2`), **origin fallback** on outage. For media systems the CDN is central to both latency and cost
(see the long-tail tricks in `case-studies.md` → YouTube).

---

## Message queue & async processing

Decouples producers from consumers so they scale and fail independently. Producers publish; workers
consume asynchronously. (Kafka, RabbitMQ, SQS, etc.)

**Why:** push slow/spiky/fragile work off the request path (image processing, sending email/SMS,
fanning out a post, calling a flaky third party). Absorb bursts as queue depth. Scale workers
independently of the web tier (grow workers when depth climbs — **queue depth is your key metric**).

**Design concerns:**
- **Delivery guarantees**: most queues are **at-least-once** → consumers must be **idempotent** or
  **dedupe** (e.g. by event ID). Exactly-once across a distributed boundary is effectively
  impossible; design for duplicates.
- **Ordering**: global ordering is expensive; often you only need per-key/per-partition ordering
  (Kafka partitions, per-channel sequence).
- **Retries + dead-letter queue (DLQ)**: retry with backoff; after N failures, park the message in a
  DLQ and alert — never silently drop.
- **Backpressure**: a growing queue is a signal, not a buffer to ignore; monitor depth and alert.

**When justified:** the work is slow, spiky, must survive a consumer outage, or must not block the
user. For 5 events a day, a queue is over-engineering — a synchronous call or a cron is right-sized.

---

## Rate limiter

Caps client request rate to prevent DoS/resource-starvation, control cost, and share capacity fairly.
Enforce **server-side** (clients can be forged). Sits in a **middleware** or an **API gateway**;
counters live in **Redis** (fast, TTL-native via `INCR`/`EXPIRE`). Returns **HTTP 429** with headers
`X-Ratelimit-Limit`, `X-Ratelimit-Remaining`, `X-Ratelimit-Retry-After`.

**Algorithms (know the trade-offs):**
| Algorithm | Mechanic | Pros | Cons |
|---|---|---|---|
| **Token bucket** | Bucket of N tokens, refilled at fixed rate; each request spends 1 | Simple, memory-efficient, **allows bursts** up to bucket size | Two params (size, refill) hard to tune. Used by Amazon/Stripe. |
| **Leaking bucket** | FIFO queue drained at a fixed rate | Smooth constant outflow, memory-efficient | Bursts fill queue with stale requests, starving fresh ones. Used by Shopify. |
| **Fixed window counter** | One counter per fixed window | Simple, memory-efficient | **Boundary burst** — up to 2× the limit across a window edge |
| **Sliding window log** | Store timestamps in a Redis sorted set; drop those outside the window | **Exact** — never exceeds the limit | High memory (stores timestamps, even for rejected requests) |
| **Sliding window counter** | `current_window + prev_window × overlap%` | Smooths spikes, memory-efficient | Approximate (assumes even prior-window distribution). Cloudflare: ~0.003% error over 400M reqs |

**Distributed challenges:**
- **Race condition** on read-check-increment → fix with **Redis Lua scripts** (atomic) or **sorted
  sets**; locks work but are too slow.
- **Synchronization** across a stateless fleet → use a **centralized Redis**, not per-server state or
  sticky sessions.
- **Latency** → edge/multi-DC limiters with eventual-consistency sync.

**Default choice:** token bucket for most APIs (bursts are usually desirable); sliding-window log only
when you need exactness and can pay the memory.

---

## Consistent hashing

Distributes keys across nodes so that **adding/removing a node remaps only ~k/n keys** instead of
almost all of them.

- **The problem it fixes:** naive `hash(key) % N` remaps *nearly every key* when N changes (a node
  dies) → a cache-miss storm / massive data movement.
- **Mechanic:** hash the output space into a **ring** (e.g. SHA-1, 0 … 2^160−1). Place servers on the
  ring; place keys on the same ring; a key belongs to the **first server clockwise**. Add/remove a
  node → only the keys in that node's arc move.
- **Virtual nodes (essential):** each physical server is placed at *many* points on the ring. Without
  them, partitions are uneven and one server can end up with most keys. More virtual nodes → smaller
  standard deviation of load (~**200 vnodes → ~5%**, ~**100 vnodes → ~10%**) at the cost of more
  metadata. Also spreads hotspots (a celebrity key's shard is split across the ring).

**Used by:** Dynamo, Cassandra, Discord, Akamai CDN, Google Maglev. Reach for it whenever you shard a
cache or datastore and expect the node set to change.

---

## Unique ID generation (distributed)

DB `auto_increment` doesn't work across many machines. Requirements are usually: **unique, 64-bit,
numeric, sortable by time, ≥ 10k IDs/sec.**

| Option | How | Verdict |
|---|---|---|
| **Multi-master auto-increment** | Each DB increments by k = #servers | Not time-ordered across servers; painful to add/remove nodes |
| **UUID** | 128-bit, generated locally, no coordination | Trivially scalable, but **128-bit**, **not time-sortable**, non-numeric |
| **Ticket server** | One central DB hands out `auto_increment` IDs | Numeric & simple, but a **SPOF** |
| **Snowflake (Twitter)** | Compose a 64-bit ID from time + machine + sequence | **The standard answer** — meets every requirement |

**Snowflake 64-bit layout:** `[1 sign][41 timestamp ms][5 datacenter][5 machine][12 sequence]`.
- Timestamp is the most-significant field → IDs **sort by time**.
- 41 bits of ms ≈ **69 years** from a custom epoch; 5+5 bits = 32 datacenters × 32 machines; 12
  sequence bits = **4096 IDs per ms per machine** (resets each ms).
- **Gotchas:** requires **clock sync (NTP)** — backward clock skew breaks monotonicity; datacenter/
  machine IDs must be fixed at startup (changing them risks collisions); sequence overflow within a
  ms means waiting for the next ms. Tune field widths per workload (fewer sequence bits + more
  timestamp bits for low-concurrency, long-lived apps).

**Default choice:** Snowflake-style when you need sortable numeric IDs; UUID when you just need
uniqueness with zero coordination and don't care about ordering or size.

---

## How these compose

Most real systems are: **LB** → stateless services (protected by a **rate limiter**) → **cache** in
front of a **replicated/sharded** datastore (sharded via **consistent hashing**, keyed by
**Snowflake IDs**), with **queues** carrying slow work to workers, and a **CDN** serving static/heavy
content. Every case study in `case-studies.md` is a specific arrangement of exactly these blocks.
