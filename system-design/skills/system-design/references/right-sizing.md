# Right-Sizing — Building Exactly What's Needed

The mark of a great engineer is not how much machinery they can deploy — it's building **the best
system needed at that time**: not a fragile shortcut to save effort, and not a speculative distributed
cathedral for traffic that will never come. Both are failures. This file is the judgment layer that
keeps every recommendation honest.

> The goal is not the *biggest* system or the *simplest* system. It's the *right* system: the minimum
> set of moving parts that meets the stated requirements at the expected scale, with a clear, cheap
> path to the next rung when scale actually changes.

---

## The scale ladder — figure out which rung you're actually on

Most designs live far lower on the ladder than excitement suggests. Use the estimates from
`design-method.md` to place the system honestly:

| Rung | Signals (from your estimates) | Right-sized answer |
|---|---|---|
| **Toy / internal** | <10 QPS, <1 GB, low stakes, few users | One box (app + DB), daily backup. Stop here. Anything more is waste. |
| **Small product** | 10s–100s QPS, <100 GB, single region | App tier + managed relational DB + a read replica + a cache. No queue unless there's slow work. |
| **Growing** | 1k–10k QPS, 100s GB–low TB, read-heavy | Stateless app fleet + LB + replicas + cache + CDN + a queue for async work. Still one primary DB. |
| **Large** | 10k–100k+ QPS, TB–PB, multi-region needs | Add sharding (consistent hashing), per-service datastores, multi-DC, heavy async, dedicated hot-path optimizations. |
| **Planet-scale** | Millions of QPS, PB+, global | Bespoke infrastructure, own CDN/peering, leaderless quorum stores, custom pipelines. Very few systems. |

**The discipline:** design for your rung **plus one clear step beyond it** — no further. If you're a
Small product, know how you'd shard later, but don't shard now.

---

## The three-question test (apply to every component you add)

Before adding *any* box — a cache, a queue, a shard, a new service, a NoSQL store — answer all three.
If you can't, you're guessing, and the default is **don't add it yet.**

1. **What specific bottleneck does this remove?** Name the measured or estimated limit: write
   throughput, p99 read latency, a SPOF, a storage-cost line, a blast radius. "Might be useful later"
   and "best practice" are not bottlenecks.
2. **What does it cost?** Every component adds latency, a failure mode, operational burden, and often a
   consistency problem:
   - A **cache** → staleness + invalidation + a cold-start SPOF.
   - A **queue** → at-least-once duplicates + ordering questions + a new thing to monitor.
   - A **shard** → lost cross-shard joins + resharding + hotspot risk.
   - A **microservice** → a network hop, a deploy pipeline, distributed debugging, data consistency
     across a boundary.
   - **Eventual consistency** → readers see stale data; you now owe conflict handling.
3. **What's the simpler thing that still meets the requirement at this scale?** Usually one of: a
   bigger box, an index, a read replica, a materialized view, a cron instead of a queue, a boring
   relational DB instead of a NoSQL cluster. Reach for the complex tool only when the numbers force it.

---

## Boring-tech defaults (what to reach for first)

Bias toward these until an estimate proves you need more. They're not the "safe/lazy" choice — at most
scales they *are* the correct engineering choice, and they leave complexity budget for the genuinely
hard part of the system.

- **A single relational database** (Postgres/MySQL) over any distributed store — until size/write
  volume genuinely exceeds one primary. It has transactions, joins, and 30 years of tooling.
- **Vertical scaling + a read replica + a cache** over sharding — until one primary can't hold it.
- **A cron / synchronous call** over a message queue — until work is slow, spiky, or must survive a
  consumer outage.
- **A monolith or a few coarse services** over fine-grained microservices — until team size or
  independent-scaling needs justify the network hops.
- **Strong consistency (one primary)** over quorum/eventual — until availability or scale forces AP.
- **Stateless app servers** always — this one *is* free and unlocks everything else.
- **Managed services** (RDS, SQS, CloudFront, managed Redis) over self-hosted — until scale/cost/
  control demands otherwise.

---

## Under-engineering is also a bug

Right-sizing cuts *both* ways. Do not ship a fragile system to save time. These are not "advanced" —
they're the floor, cheap, and their absence is a real defect at almost any scale:

- **No SPOF on the critical path** — the one copy of the data, a single LB, a single cache the system
  can't run without. Redundancy at every critical tier is table stakes.
- **Durability for data you can't recreate** — backups, replication, "can we lose this write?" answered
  honestly per dataset.
- **Graceful degradation** — when a dependency is down, degrade (serve stale, queue, shed load) instead
  of cascading into a full outage.
- **Idempotency + retries** on anything behind a network or a queue.
- **Basic observability** — you cannot operate what you cannot see; logs + metrics + alerts are part of
  the design, not an afterthought.
- **Backpressure / rate limiting** on anything exposed to unbounded load.

The test for the floor: *"When this one component fails at 3am, does the system degrade or does it
die?"* If it dies and the data's gone, you under-engineered — regardless of how simple it looks.

---

## Common over-engineering traps (and the right-sized fix)

| Trap | Reality | Right-sized fix |
|---|---|---|
| Microservices from day one | Distributed monolith: all the network pain, none of the independence | Modular monolith; split a service out when it needs independent scaling/deploys |
| Sharding a small DB | 10k rows don't need sharding; you've forfeited joins for nothing | Index it; replica + cache; vertical scale |
| Kafka for a handful of events/day | A cluster to operate for near-zero load | A DB table, a cron, or a synchronous call |
| Multi-region for a regional product | 10× ops complexity, cross-region consistency pain | One region + backups; add regions when users are actually global |
| NoSQL "for scale" with relational data | Hand-rolling joins and transactions you deleted | Relational DB; revisit only when a real access pattern demands NoSQL |
| Caching everything | Invalidation bugs + stale data + a new SPOF | Cache the measured hotspot only |
| Custom infra (own queue/DB/CDN) | Months rebuilding a worse version of a managed service | Managed service until scale/cost genuinely forces custom |

---

## The one-paragraph judgment

Place the system on the ladder using real estimates. Default to boring, proven, single-primary,
stateless-app architecture. Add each piece of complexity **only** when a named bottleneck forces it,
and pay the floor-level reliability costs (no SPOF, durability, degradation, observability) at *every*
rung. Design for today's scale plus one clear step — and say out loud what that next step is. That is
what "neither over-engineered nor a fragile shortcut" means in practice.
