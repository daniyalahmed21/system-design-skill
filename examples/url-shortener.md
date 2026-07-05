# URL Shortener — Design

> A sample produced with the **system-design skill** in *design mode*, following the 9-section
> design-doc template. Every diagram is [Eraser](https://eraser.io) diagram-as-code — paste any
> block into [app.eraser.io](https://app.eraser.io) to render it, or let the connected Eraser MCP
> render it for you. Live rendered architecture diagram for this doc:
> **https://app.eraser.io/workspace/nULO2t4rMXFXx27mxN71?diagram=eJjJ1qn-rVJen7HAVd3a**

## 1. Requirements

**Functional:** shorten a long URL → short key; redirect short key → long URL; optional custom alias
and expiry; count clicks.
**Non-functional:** read-heavy (100:1), redirect p99 < 50 ms, 99.9% availability, links effectively
permanent (5-yr retention), redirect correctness matters more than click-count accuracy.
**Out of scope:** user accounts/dashboards, abuse/malware scanning (assume a separate service).
**Assumptions:** 100M new links/day, 100:1 read:write, ~500 B per record.

## 2. Estimation (back-of-envelope)

- **Write QPS:** 100M / 86,400 ≈ **1.2k/s**, peak ~2× ≈ **2.4k/s**.
- **Read QPS:** 10B / 86,400 ≈ **115k/s**, peak ~2× ≈ **230k/s**.
- **Storage:** 100M/day × 365 × 5 yr ≈ 182B records × 500 B ≈ **~91 TB** over 5 years.
- **Key space:** base62, 7 chars = 62⁷ ≈ **3.5 trillion** keys — decades of headroom.
- **Cache:** the hot ~20% of reads dominate; a few hundred GB of Redis holds the working set.
- **What the numbers decide:** 230k read QPS ⇒ **serve redirects from cache + read replicas**, never
  the primary. 91 TB and 2.4k write QPS ⇒ single primary is fine *now*; keep a sharding path ready.

## 3. API / interface

- `POST /shorten { longUrl, customAlias?, expiry? } → { shortUrl }` — idempotent per (longUrl, owner).
- `GET /{key} → 301` redirect to the long URL (301 = cacheable/permanent; use 302 if you must count
  every click at the origin).
- `GET /{key}/stats → { clicks }` — eventually consistent.

## 4. Data model & storage

Access pattern is a pure key lookup (`key → longUrl`) at huge read volume — a **KV store or a simple
indexed SQL table** both fit; start with SQL (primary + read replicas) for operability, move the
mapping to a KV store if/when writes outgrow one primary. Analytics is append-heavy and tolerant of
lag → its own store.

```eraser
links [icon: link, color: blue] {
  key string pk
  long_url string
  created_at timestamp
  expiry timestamp
  owner_id string fk
}

click_events [icon: activity, color: green] {
  id string pk
  key string fk
  ts timestamp
  country string
}

links.key < click_events.key   // one link has many click events
```

## 5. High-level design

Client → CDN → load balancer → **stateless API tier** → cache + data tier, with clicks pushed off
the request path onto a queue. This is the rendered diagram linked at the top.

```eraser
direction right
colorMode pastel

Client [icon: monitor]
CDN [icon: cloudflare]

LB [icon: aws-elastic-load-balancing]
API [icon: aws-ec2, label: "API service (x N, stateless)"]
KeyGen [icon: aws-lambda, label: "Key Generation Service"]

Queue [icon: aws-sqs, label: "Click event queue"]
Worker [icon: aws-lambda, label: "Analytics workers"]

Cache [icon: redis, label: "Redis (hot short-links)"]

Data tier {
  Primary [icon: aws-rds, label: "Primary DB (key -> URL)"]
  Replica [icon: aws-rds, label: "Read replicas"]
}
Analytics [icon: aws-dynamodb, label: "Analytics store"]

Client > CDN: request
CDN > LB
LB > API: distribute
API > KeyGen: get unique key
API > Cache: cache-aside read
API > Replica: read on miss
API > Primary: write mapping
Primary > Replica: replication
API > Queue: async click event
Queue > Worker
Worker > Analytics
```

**Walk of a redirect:** `GET /{key}` hits the CDN; on miss it reaches the API, which checks Redis; on
a cache miss it reads a replica, backfills Redis, returns a 301, and fires a click event onto the
queue — off the hot path.

## 6. Deep dive: unique key generation

The one genuinely hard part. Options: (a) **hash(longUrl)** truncated to 7 base62 chars — collisions
need ret…-with-salt; (b) a **counter → base62** via a Key Generation Service that hands out ranges to
each API instance (no coordination per request, no collisions); (c) random 7-char with a
uniqueness check. Choose **(b)**: a KGS pre-generates keys and leases blocks, so each API box mints
keys locally. The write flow and the celebrity-of-URL-shorteners concern (a viral link) both live in
the read path, which is cache-served.

```eraser
Client > API: POST /shorten {longUrl}
activate API
API > KeyGen: next key (from leased block)
API > Primary: INSERT key -> longUrl
API > Client: 201 {shortUrl}
deactivate API

Client > API: GET /{key}
activate API
alt [label: cache hit] {
  API > Cache: GET key
  API > Client: 301 Location: longUrl
}
else [label: cache miss] {
  API > Replica: SELECT long_url
  API > Cache: SET key (backfill)
  API > Client: 301 Location: longUrl
}
API > Queue: click event (async)
deactivate API
```

## 7. Scale & bottlenecks

- **Redirect read volume (230k QPS):** absorbed by CDN + Redis + read replicas; the primary never
  serves redirects. Add replicas / Redis shards as reads grow.
- **Single primary for writes:** fine at 2.4k/s. **Next step when writes 10×:** shard `links` by key
  (consistent hashing) — the schema is already single-key, so sharding is clean.
- **Hot key (viral link):** cache + CDN make this a non-issue; it's the *best* case, not the worst.
- **Queue/worker lag:** click counts trail reality — acceptable per the requirements.

## 8. Trade-offs & failure modes

- **Optimized for:** redirect latency and read scale. **Traded away:** exact real-time click counts,
  and strong consistency on stats.
- **Failure modes:** Redis down → reads fall through to replicas (slower, still correct). A replica
  down → LB routes to others. Primary down → reads keep serving from cache/replicas; writes pause
  until failover. Queue down → drop/spool click events; redirects unaffected.
- **Next scaling step at 10× load:** shard the primary and add a second cache tier / region.

## 9. Right-sizing note

This sits on the **"one primary + replicas + a cache"** rung — the minimum that meets 230k read QPS
and 91 TB. We deliberately did **not** shard the database, run Kafka, or go multi-region yet: at 2.4k
writes/s a single primary is comfortable, and every one of those adds operational cost with no
bottleneck to justify it *today*. The sharding and multi-region paths are pre-planned (single-key
schema, stateless tier) so the jump is cheap when the numbers demand it.
