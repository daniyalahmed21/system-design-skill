# The Design Method & Back-of-Envelope Estimation

The method exists to stop two failure modes: designing before you understand the requirements, and
designing before you know the scale. Estimation (step 2) is the single most skipped and most
important step — it is what tells you whether the answer is "one Postgres box" or "a sharded,
replicated, cached, queued fleet." Do it before you draw anything.

---

## Step 1 — Scope & requirements

Separate three things and write them down explicitly:

**Functional requirements** — what the system does, as a short verb list. ("Shorten a URL and
redirect it." "Publish a post; show a friend's feed." "Send push/SMS/email.") Cut aggressively;
most interview-style prompts hide 10 features and you design 2 well.

**Non-functional requirements** — the properties that actually shape the architecture:
- **Scale**: DAU/MAU, requests/sec, data volume, growth rate.
- **Latency**: p50/p99 targets. "<100ms for autocomplete", "smooth streaming."
- **Availability**: how many nines; what "down" costs.
- **Consistency**: strong vs eventual — can a reader briefly see stale data? (A bank balance can't;
  a like-count can.)
- **Durability**: can we ever lose a write? (A notification may be delayed but not lost; a draft
  autosave must survive a crash.)
- **Cost**: is bandwidth/storage the dominant expense? (For video, egress *is* the design problem.)

**Out of scope** — say what you are *not* building. It prevents scope creep and signals judgment.

Ask for the numbers that drive estimation. If the user can't give them, **state the assumption you're
designing to** ("I'll assume 10M DAU, 10:1 read:write") and design to that — an explicit assumption is
a design input; a silent guess is a bug.

---

## Step 2 — Back-of-envelope estimation

You are computing five numbers: **QPS**, **peak QPS**, **storage over the retention window**,
**bandwidth**, and **memory needed for cache**. These decide the architecture. Round hard — you want
the order of magnitude, not accuracy.

### The cheat-sheet

**Powers of 2 (data volume):**
| Power | Value | Name |
|---|---|---|
| 2^10 | ~1 thousand | 1 KB |
| 2^20 | ~1 million | 1 MB |
| 2^30 | ~1 billion | 1 GB |
| 2^40 | ~1 trillion | 1 TB |
| 2^50 | ~1 quadrillion | 1 PB |

**Latency numbers every engineer should know (orders of magnitude):**
| Operation | Time |
|---|---|
| L1 cache reference | ~1 ns |
| Branch mispredict | ~3 ns |
| L2 cache reference | ~4 ns |
| Mutex lock/unlock | ~17 ns |
| Main memory reference | ~100 ns |
| Compress 1KB (Zippy) | ~2 µs |
| Read 1MB sequentially from memory | ~10 µs |
| Round trip within same datacenter | ~500 µs |
| Read 1MB sequentially from SSD | ~1 ms |
| Read 1MB sequentially from disk (HDD) | ~20–30 ms |
| Send packet CA→Netherlands→CA | ~150 ms |

Takeaways to reason with: **memory is fast, disk is slow, network is slower, cross-continent is
brutal.** Avoid disk seeks; batch and compress before sending over the wire; keep hot data in memory;
a request that crosses an ocean costs ~150ms no matter what you do — put a CDN/edge closer.

**Availability → downtime budget:**
| Availability | Downtime/year |
|---|---|
| 99% | 3.65 days |
| 99.9% | 8.77 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |

Each extra nine is roughly 10× the cost and effort. Don't promise five nines for a hobby feature.

### The formulas

```
QPS (writes)      = daily_writes / 86,400              (seconds in a day ≈ 86,400 ≈ 10^5)
QPS (reads)       = QPS_writes × read:write_ratio
Peak QPS          ≈ 2 × average QPS                    (rule of thumb; use real diurnal curve if known)
Storage / year    = daily_writes × avg_record_size × 365
Storage / N years = Storage/year × N
Bandwidth (egress)= reads/sec × avg_response_size
Cache memory      = (hot fraction, often 20%) × daily reads × item_size   (the 80/20 rule)
Servers needed    ≈ peak QPS / per-server capacity     (know your service's per-box throughput)
```

### Worked examples (from real designs)

**URL shortener** — 100M new URLs/day, 10:1 read:write, 100 bytes/URL, 10-year retention:
- Writes/sec = 100M / 86,400 ≈ **1,160/s**. Reads ≈ **11,600/s**.
- 10-yr records = 100M × 365 × 10 = **365 billion**.
- Storage = 365B × 100 bytes ≈ **36.5 TB**.
- Short-code length: smallest n with 62ⁿ ≥ 365B. 62⁶ ≈ 56.8B (too few), 62⁷ ≈ 3.5T (enough) → **7
  characters**. (This is why tiny-URL codes are ~7 chars — it's derived, not chosen.)

**Web crawler** — 1B pages/month, 500 KB/page, 5-year storage:
- QPS = 1B / (30 × 86,400) ≈ **400 pages/s**; peak ≈ **800/s**.
- Monthly storage = 1B × 500KB = **500 TB/month** → 5 years ≈ **30 PB**.

**Autocomplete** — 10M DAU, 10 searches/day, one request *per keystroke* (~20 chars/query), 20 B/query:
- QPS = 10M × 10 × 20 / 86,400 ≈ **24,000/s**; peak ≈ **48,000/s**. (The per-keystroke multiplier is
  the trap — it 20×'s your QPS and forces the whole trie-in-memory design.)

**Video (YouTube)** — 5M DAU, 10% upload 1 video/day at 300MB:
- Daily storage = 5M × 10% × 300MB = **150 TB/day**.
- CDN egress cost = 5M × 5 videos × 0.3GB × $0.02/GB ≈ **$150,000/day**. Here estimation reveals that
  *bandwidth cost is the design problem*, which redirects the entire deep-dive toward long-tail CDN
  economics rather than storage or compute.

The lesson in each: **the estimate chooses the architecture.** 24k QPS means in-memory serving. 30 PB
means blob storage and tiered cost. $150k/day egress means the hard problem is economics, not code.

---

## Step 3 — API / interface

Define the operations at the boundary — REST endpoints, RPC methods, queue message shapes, or library
signatures. Keep it small and honest:

- Name the operation, its inputs, its output, and its error/throttle behavior.
- Decide idempotency (can a retry safely repeat this write?) — critical for anything behind a queue.
- Pick response semantics deliberately (e.g. URL shortener redirect: **301 permanent** offloads the
  server but kills click analytics; **302 temporary** keeps every hit flowing through you for
  analytics — a real trade-off, not a default).

The API is the contract. Agreeing on it here prevents the data model and the deep-dive from drifting
apart.

---

## Step 4 — Data model & storage choice

Model entities and relationships, then derive the store **from the access patterns**:
- What are the read patterns (point lookups by key? range scans? prefix search? joins across entities?)
- What are the write patterns (append-heavy? update-in-place? high concurrency on one row?)
- What consistency does each access need?

Only then choose SQL vs a NoSQL family. Full decision guidance, the four NoSQL families, replication,
sharding, and consistency mechanics are in `data-and-consistency.md`. For detailed schema, index, and
migration work, hand off to the `database-design` skill.

---

## Step 5 — High-level design

Draw the smallest box diagram that satisfies steps 1–4:
```
Clients → DNS → Load Balancer → [stateless service tier] → [data tier: DB + cache]
                                        │
                                        └──→ Message Queue → Workers → (side effects)
```
Label the sync path (request/response) and the async path (queued work). Put static/heavy content on a
CDN. Keep the service tier stateless so it scales horizontally. Resist adding any box you can't tie to
a requirement or an estimate.

---

## Step 6 — Deep-dive the hard parts

Identify the 1–3 components that carry the genuine difficulty and design them in detail. The rest is
plumbing that any competent engineer can fill in. Examples of "the hard part" per system:
- News feed → the **fanout** strategy (push/pull/hybrid).
- Chat → **connection management + message ordering + presence**.
- Autocomplete → the **trie build/serve/shard** pipeline.
- KV store → **partitioning + replication + quorum + conflict resolution**.
- Video → the **transcoding DAG + adaptive streaming + egress cost**.

Spend your design budget here. See `case-studies.md` for how each of these is actually built.

---

## Step 7 — Identify bottlenecks & scale

Walk the system and ask at each tier: *what breaks first as load grows?*
- **Single points of failure** → add redundancy (LB pair, replicas, multi-AZ).
- **A tier that can't scale horizontally** → make it stateless / partition it.
- **Read bottleneck** → cache, then read replicas.
- **Write bottleneck** → shard, or move writes async through a queue.
- **Hot key / celebrity** → hybrid strategies, dedicated shards, consistent hashing.
- **Slow synchronous work** → push it to workers behind a queue.

Add complexity *only at the tier that has the bottleneck.* This is where `scaling-playbook.md` and
`right-sizing.md` do the work.

---

## Step 8 — Trade-offs & wrap-up

Close by stating, in plain terms:
- **What you optimized for** and **what you traded away** (e.g. "chose eventual consistency for
  availability; readers can see a like-count that's a few seconds stale").
- **Failure modes**: for each major component, what happens when it dies, and how the system degrades
  (ideally degrades gracefully, not catastrophically).
- **The next scaling step**: the one concrete change you'd make when load 10×'s. Naming it proves the
  design has a growth path and that you stopped at the right rung *on purpose.*
