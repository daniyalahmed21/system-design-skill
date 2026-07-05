# Scaling Playbook — From Zero to Millions

An architecture is grown **one bottleneck at a time.** You do not start at the end. Each step below
states *what* you add, *why*, and — most importantly — *when* it becomes worth the added complexity.
Adding a step before its trigger is over-engineering; skipping a step past its trigger is how systems
fall over at launch. Know which rung you're on and why.

Use this as the checklist for step 7 of the design method: walk the rungs, stop at the one the
estimates justify, and name the next one as your growth step.

---

## Rung 1 — Single server

Web server, application logic, database, and cache all on one box. Perfectly fine for a prototype,
internal tool, or low traffic.

Request flow: user → **DNS** (a paid third-party service resolves domain → IP) → **HTTP** request →
server returns **HTML** (browsers) or **JSON** (mobile/API clients).

**Move on when:** one box can no longer serve both application traffic and data traffic, or you need
any resilience (a single box is a total SPOF).

## Rung 2 — Separate the database tier

Pull the DB onto its own server so the **web/app tier** and the **data tier** scale independently.
This is also the moment you choose your database (see `data-and-consistency.md` for the full SQL-vs-
NoSQL decision). Default to a relational DB unless the access patterns clearly say otherwise.

## Rung 3 — Load balancer + multiple stateless web servers

Before scaling out, know the two axes:
- **Vertical (scale up)**: bigger box (more CPU/RAM). Simple, but a hard hardware ceiling, no
  failover, still a SPOF. Great first move; runs out eventually.
- **Horizontal (scale out)**: more boxes behind a load balancer. The path for large scale.

Put a **load balancer** in front of a pool of web servers. Clients hit the LB's **public IP**; the LB
forwards to web servers over **private IPs** (unroutable from the internet — more secure). Wins: **no
SPOF at the web tier** (server dies → traffic reroutes = failover) and **graceful growth** (add a
server, the LB absorbs it).

**Prerequisite:** the web tier must be **stateless** — see Rung 7. (In practice you make it stateless
here.)

## Rung 4 — Database replication (primary/replica)

Add read replicas to remove the DB SPOF and scale reads.
- **Writes → primary** only. **Reads → replicas**, spread across them.
- Most apps are read-heavy, so multiplying read capacity across replicas is a large, cheap win.
- Benefits: parallel read performance, **reliability** (data survives losing a node), **HA** (serve
  from another node if one dies).
- **Failover**: replica dies → reads shift to primary/another replica until a replacement is built.
  Primary dies → a **replica is promoted** (messy in practice — the promoted node may lag the failed
  primary; reconciled via replication logs/scripts).

**Add when:** reads are saturating the single DB, or you need the DB to survive a node failure.

## Rung 5 — Cache tier

An in-memory store (Redis/Memcached) between web servers and DB for **frequently read, rarely changed**
data. Cuts DB load and latency dramatically.

**Cache-aside pattern:** check cache → **hit** returns it; **miss** → read DB, write value into cache
with a TTL, return it. Pitfalls to design for: **TTL tuning** (too short = constant reloads, too long
= stale), **consistency** (cache + DB writes aren't atomic), **eviction** (LRU is the common default;
also LFU, FIFO), **SPOF** (one cache node is a SPOF — run several), and **hot key / thundering herd**
(one popular key, or a mass simultaneous miss on the same expired key, stampeding the DB). Full
mechanics in `building-blocks.md`.

**Add when:** the same expensive reads repeat and the DB read tier is the bottleneck. Do *not* add a
cache "for speed" before you have a measured read hotspot — it's a new failure mode and a new
consistency problem.

## Rung 6 — CDN

A geographically distributed edge network caching **static content** (JS/CSS/images/video) near users.
Example latency: **~30ms from edge vs ~120ms from origin.** Flow: request static asset via CDN URL →
edge cache hit serves it; miss → fetch from origin, cache with TTL, serve. Watch: **cost** (CDNs bill
transfer — don't cache cold assets), **TTL/invalidation** (via API or versioned URLs like
`img.png?v=2`), and **origin fallback** on CDN outage.

**Add when:** you serve static/heavy assets to a geographically spread audience. For a media-heavy
system (video), the CDN is not an add-on — it's the core of both performance *and* cost.

## Rung 7 — Stateless web tier

Move session/state **off** the web servers into a shared store (Redis/DB). Then any request can hit
any server, and you can **autoscale** freely.
- **Stateful (bad for scale):** session pinned to one server → sticky sessions → painful failover and
  scaling.
- **Stateless (good):** servers hold no session; they fetch state from a shared data store.

This is the enabler for Rungs 3 and 8. Get here early.

## Rung 8 — Multiple data centers / regions

Serve users from the nearest region for latency and disaster tolerance.
- **geoDNS** routes users to the closest DC (e.g. x% US-East, rest US-West).
- **Failover:** a DC goes down → geoDNS sends 100% of traffic to a healthy DC.
- **Challenges:** correct traffic routing, **cross-DC data synchronization/replication** (the hard
  one), and deploying/testing identical stacks everywhere via automation.

**Add when:** you have a genuinely global user base or a hard DR requirement. This is a large step in
operational complexity — don't take it for a single-region product.

## Rung 9 — Message queue (async decoupling)

Insert a queue so components scale and fail independently. **Producers** publish jobs; **consumers
(workers)** process them asynchronously. Producer can publish while consumers are down; consumers can
drain while producers are quiet. Classic use: web servers enqueue "process this photo"; a worker pool
crops/encodes on its own schedule. Payoff: producer and consumer **scale independently** — grow
workers when the queue backs up. Full mechanics (delivery guarantees, idempotency, DLQ, ordering) in
`building-blocks.md`.

**Add when:** work is slow, spiky, or must not block the request path; or when you need to decouple a
fast producer from a slow/fragile consumer (e.g. third-party APIs).

## Rung 10 — Logging, metrics, automation

As the system and team grow, this stops being optional:
- **Logging** — errors, aggregated to a central searchable service.
- **Metrics** — host-level (CPU/mem/IO), aggregated (per-tier health), and **business** (DAU,
  retention, revenue).
- **Automation** — CI/CD, automated build/test/deploy, autoscaling, alerting.

You cannot operate rungs 8+ without this. It is the difference between a design that works on a slide
and one that survives production.

## Rung 11 — Database scaling (the last resort for the data tier)

- **Vertical:** a bigger DB box (RDS instances go up to ~24 TB RAM). Buys time; hits a ceiling; raises
  SPOF risk and cost.
- **Horizontal (sharding):** split data across **shards**, each holding a subset with the same schema.
  - **Shard key**: the column that picks the shard (e.g. `user_id % 4`). Must distribute evenly.
  - **Challenges** — this is why sharding is *last*:
    - **Resharding**: a shard fills or skews → change the hash and migrate data. Mitigated with
      **consistent hashing** (`building-blocks.md`).
    - **Celebrity / hotspot**: a few hot keys land on one shard and overload it → dedicated shards or
      finer partitioning.
    - **Cross-shard joins**: you can't easily join across shards → **denormalize** so queries hit one
      shard.

**Add when:** the write volume or data size genuinely exceeds what a replicated, cached, vertically-
scaled primary can hold. Sharding is powerful and expensive in complexity — cache and replicate first,
shard only when the numbers force it.

---

## The general principles (memorize these)

- **Keep the web tier stateless.**
- **Build redundancy at every tier** — no single points of failure.
- **Cache aggressively** — but own the invalidation.
- **Host static assets in a CDN.**
- **Replicate before you shard; shard only when you must.**
- **Decouple with queues** — push slow/spiky work off the request path.
- **Split into services** as the org and system grow (independently deployable).
- **Monitor everything and automate** — CI/CD, autoscaling, alerting.

The playbook is a ladder, not a destination. The skill is stopping on the right rung: the estimates
from `design-method.md` tell you which bottleneck is real *now*, and `right-sizing.md` keeps you from
climbing past it.
