---
name: system-design
description: >-
  Design a backend/distributed system end-to-end, or review one, at a staff/principal level —
  right-sized for its actual scale, neither over-engineered nor fragile. Use this skill whenever
  the user is designing a new system or service, sketching an architecture, doing capacity/back-of-
  envelope estimation, choosing between SQL/NoSQL, adding caching/queues/sharding/replication,
  deciding push vs pull / sync vs async / strong vs eventual consistency, sizing for growth, or
  reviewing an existing architecture for scalability, reliability, cost, and bottlenecks — even if
  they never say "system design". Trigger on requests like "design a URL shortener / chat / feed /
  notification system", "how should I architect this service", "will this scale", "how do I handle
  this many users/requests", "should this be a queue or a cron", "how do I make this reliable",
  "estimate the capacity", or when planning any service that touches traffic, storage, consistency,
  or failure at scale. This is the backend/distributed sibling of `frontend-system-design` and
  `database-design` — reach for those for client-side data flow and detailed schema/index work.
---

# System Design (end-to-end, right-sized)

A system is a set of components connected by an unreliable network, each of which can fail, saturate,
or fall behind. Good design is not about knowing the fanciest technique — it is about **choosing the
minimum set of moving parts that meets the requirements at the expected scale, with a clear upgrade
path when scale changes.** Over-engineering (sharding a table with 10k rows, a Kafka cluster for 5
events/day) is a bug. Under-engineering (a single box with no replica holding the only copy of the
data) is also a bug. This skill produces the design in between: **the best system needed at that time.**

## The two modes

**Design mode** — the user is building something new (or a new subsystem). Run the design method
below top to bottom and produce a design doc.

**Review mode** — the user has an architecture (in code, a diagram, or their head) and wants it
audited for scale, reliability, cost, or a specific symptom ("will this survive launch?", "why is
this slow?"). Map their current design onto the building blocks, find the missing or oversized
pieces, and produce a prioritized findings list. Ground every finding in their actual system.

Scope to what was asked. A full greenfield design runs every step; "should this be a queue?" runs
just the relevant building block plus the right-sizing check.

## The design method — run in this order

Never jump to a diagram. The order matters: each step constrains the next, and skipping estimation
is how people end up sharding a database that fits on one laptop.

1. **Scope & requirements.** Pin down functional requirements (what it does), non-functional
   requirements (scale, latency, availability, consistency, durability, cost), and explicit
   out-of-scope. Ask for the numbers that drive everything: DAU, read:write ratio, payload size,
   retention, growth. If the user doesn't know, state the assumption you're designing to.
2. **Back-of-envelope estimation.** Turn the numbers into QPS, peak QPS, storage/year, bandwidth,
   and memory-for-cache. These decide whether you need one box or one thousand. Cheat-sheet and
   worked examples in `references/design-method.md`.
3. **API / interface.** Define the handful of operations (endpoints, message types, or method
   signatures) at the system boundary. This forces agreement on what the system actually promises.
4. **Data model & storage choice.** Entities, relationships, access patterns → then pick the store
   (SQL vs the four NoSQL families) *from the access patterns, not from fashion*. Capture the model
   as an **Eraser ERD** (`references/diagramming-eraser.md`). See `references/data-and-consistency.md`.
5. **High-level design.** Draw the boxes: clients → LB → stateless service tier → data tier, plus
   the async paths. Render this as an **Eraser cloud-architecture diagram** — see
   `references/diagramming-eraser.md`. Keep both the picture and the system the simplest thing that
   satisfies steps 1–4.
6. **Deep-dive the hard parts.** Every system has 1–3 components that carry the real difficulty
   (the fanout for a feed, the transcoding DAG for video, the trie for autocomplete, the quorum for
   a KV store). Design those in detail; the rest is plumbing. For a tricky ordering (fanout, quorum
   write, auth handshake), add an **Eraser sequence diagram** of the flow.
7. **Identify bottlenecks & scale.** Walk the scaling playbook (`references/scaling-playbook.md`):
   where is the single point of failure, the hot key, the tier that can't scale horizontally? Add
   caching, replication, sharding, queues, CDN — *only where a bottleneck actually exists.*
8. **Trade-offs & wrap-up.** State what you optimized for and what you gave up, the failure modes
   and how the system degrades, and the concrete next scaling step when load 10×'s.

## The right-sizing rule (the whole point)

For every component you add, answer three questions. If you can't, you're guessing.

- **What bottleneck does this remove?** Name the specific limit (write throughput, read latency, a
  SPOF, storage cost). "It might be useful later" is not a bottleneck.
- **What does it cost?** Every box adds latency, failure modes, operational burden, and consistency
  headaches. A cache adds a staleness/invalidation problem. A queue adds at-least-once duplicates.
  A shard adds cross-shard joins and resharding.
- **What's the simpler thing that still meets the requirement at this scale?** Often a bigger box, a
  read replica, or an index beats a distributed system. Reach for the complex tool only when the
  numbers from step 2 demand it.

Full decision framework — the ladder from "one server" up to "planet-scale", and how to tell which
rung the requirements actually sit on — is in `references/right-sizing.md`. **Read it before
recommending any distributed technique.**

## Quick reference — problem → technique

Each row points at the building block that solves it. Depth (mechanics, parameters, trade-offs) is
in the linked reference file — read it before designing or recommending that piece.

| The problem you're facing | The technique | Where |
|---|---|---|
| Too much traffic for one server; SPOF at the web tier | Load balancer + stateless horizontal scaling | `building-blocks.md` |
| Reads dominate; DB is the read bottleneck | Read replicas (primary/replica replication) | `data-and-consistency.md` |
| Same expensive read over and over | Cache-aside (with TTL, eviction, invalidation) | `building-blocks.md` |
| Static/heavy assets slow & far from users | CDN | `building-blocks.md` |
| Slow work blocking the request path; spiky load | Message queue + workers (async) | `building-blocks.md` |
| Data too big / writes too many for one DB | Sharding (+ consistent hashing to reshard cheaply) | `data-and-consistency.md` |
| Adding/removing nodes remaps everything | Consistent hashing (with virtual nodes) | `building-blocks.md` |
| Need unique, time-sortable IDs across machines | Snowflake-style 64-bit ID (vs UUID / ticket server) | `building-blocks.md` |
| Protect an API / share capacity fairly | Rate limiter (token bucket & the window algorithms) | `building-blocks.md` |
| Deliver a post to millions of followers | Fanout: push vs pull vs hybrid (celebrity problem) | `case-studies.md` |
| Real-time bidirectional messaging | WebSocket + stateful connection servers | `case-studies.md` |
| Prefix search in <100ms | Trie with cached top-k per node | `case-studies.md` |
| Availability during network partitions | AP design: quorum (N/W/R), vector clocks, hinted handoff | `data-and-consistency.md` |
| Only sync what changed in a large file | Block storage + delta sync + dedup | `case-studies.md` |
| Serve huge media cheaply | Blob storage + CDN + transcoding + long-tail cost tricks | `case-studies.md` |

## Reference files

- `references/design-method.md` — the estimation cheat-sheet (latency numbers, powers of 2, QPS/
  storage formulas) and worked back-of-envelope examples; the full step-by-step method.
- `references/scaling-playbook.md` — scale from zero to millions: the exact evolution of an
  architecture, each step's *what / why / when-to-add*, and the DB scaling trade-offs.
- `references/building-blocks.md` — the reusable primitives: load balancing, caching, CDN, message
  queues, rate limiting, consistent hashing, unique-ID generation — mechanics + parameters + when.
- `references/data-and-consistency.md` — SQL vs the four NoSQL families, replication, sharding,
  CAP, quorum (N/W/R), consistency models, versioning/vector clocks, storage engines (LSM vs B-tree),
  gossip, hinted handoff, Merkle-tree anti-entropy.
- `references/case-studies.md` — the classic designs distilled to *insight → core technique →
  gotchas*: URL shortener, web crawler, notification, news feed, chat, autocomplete, YouTube, Drive,
  distributed KV store. Use these as pattern templates, not answers to copy.
- `references/right-sizing.md` — the anti-over/under-engineering framework: the scale ladder, "boring
  tech wins" defaults, and the checklist for deciding whether a technique is justified *yet*.
- `references/diagramming-eraser.md` — express the design visually as Eraser diagram-as-code:
  cloud-architecture (step 5), ERD (step 4), and sequence (step 6) syntax, plus when to use each and
  how to render/share. **Read it before drawing any diagram.**
- `references/design-doc-template.md` — the output format for a design, and the findings format for a
  review.

## Guiding principle for every recommendation

Ask: *what breaks first as this grows, and what does a user experience when a component fails?*
Design for the scale the requirements actually state (with one clear step beyond it), keep the web
tier stateless, cache and replicate before you shard, push work off the request path with queues,
and add each piece of complexity only when a named bottleneck forces it. The mark of a great design
is not how much it contains — it's that every part earns its place.
