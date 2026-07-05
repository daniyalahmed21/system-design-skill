# Output Templates — Design Doc & Review Findings

Two formats. Use the **Design Doc** when creating a system (design mode); use the **Review Findings**
when auditing one (review mode). Keep both tight and specific — no padding. A design doc that fits on
two screens and answers the hard questions beats ten pages of boilerplate.

---

## Design Doc template

```markdown
# <System> — Design

## 1. Requirements
**Functional:** <short verb list of what it does>
**Non-functional:** scale (DAU, QPS), latency (p50/p99), availability (# nines),
  consistency (per operation), durability, cost driver.
**Out of scope:** <what we deliberately are not building>
**Assumptions:** <explicit numbers we're designing to, where the user didn't specify>

## 2. Estimation (back-of-envelope)
- Write QPS / Read QPS / Peak QPS: <values + the arithmetic>
- Storage over <N> years: <value + arithmetic>
- Bandwidth / cache memory: <values>
- **What the numbers decide:** <the architectural consequence — e.g. "24k peak QPS → serve
  from in-memory cache" / "fits one Postgres box → no sharding">

## 3. API / interface
<the handful of operations at the boundary: name, inputs, output, error/throttle behavior,
 idempotency, notable semantics (e.g. 301 vs 302)>

## 4. Data model & storage
<entities, relationships, key access patterns → chosen store(s) and WHY (from access patterns).
 Note per-dataset choices if mixed (e.g. SQL for metadata, KV for the big data).
 Include an Eraser ERD (```eraser code block) — see references/diagramming-eraser.md.>

## 5. High-level design
<Eraser cloud-architecture diagram (```eraser code block): clients → LB → stateless services →
 data tier, plus async/queue paths and CDN. One paragraph walking a request through it.
 See references/diagramming-eraser.md.>

## 6. Deep dive: <the 1–3 hard parts>
<detailed design of the components that carry the real difficulty — the fanout, the trie, the
 quorum, the transcoding DAG. This is where most of the doc's length goes. Add an Eraser sequence
 diagram for any flow whose ordering is the hard part.>

## 7. Scale & bottlenecks
<walk the tiers: SPOFs, hot keys, the tier that can't scale horizontally, and the specific
 technique applied at each — caching / replication / sharding / queue / CDN. Only where a real
 bottleneck exists.>

## 8. Trade-offs & failure modes
- **Optimized for:** <X>. **Traded away:** <Y>.
- **Failure modes:** for each major component — what happens when it dies, how the system degrades.
- **Next scaling step:** the one concrete change when load 10×'s.

## 9. Right-sizing note
<one paragraph: which rung on the scale ladder this sits on, why this is the minimum that meets
 the requirements, and what we deliberately did NOT build (and when we would).>
```

---

## Review Findings template

Use when auditing an existing architecture. Ground every finding in the user's actual system
(cite the component, file, or diagram element). Triage by severity. When the current architecture
isn't already drawn, an Eraser "as-is" diagram (references/diagramming-eraser.md) makes the findings
easier to locate — mark the problem edges/nodes (e.g. `[color: red]`).

```markdown
# <System> — Architecture Review

## Summary
<2–4 sentences: what the system is, the scale it's built for vs the scale it targets, and the
 headline verdict — is it right-sized, over-engineered, or fragile?>

## Findings (by severity)

### Critical — data loss, SPOF on critical path, correctness/security holes, cascading failure
- **<finding>** — <where> — <why it breaks and at what load> — **Fix:** <concrete change>

### High — real scale/reliability limits that will bite at the stated target
- ...

### Medium — maintainability, cost, consistency risks; over-engineering to remove
- ...

### Low — polish, minor hardening, nice-to-haves
- ...

## Right-sizing assessment
- **Under-built:** <missing floor-level pieces — redundancy, durability, degradation, observability>
- **Over-built:** <complexity to remove — premature sharding/microservices/queues/NoSQL>
- **Recommended order of work:** <highest-value, lowest-risk first>
```

---

## Severity rubric (shared)

- **Critical** — data loss, a single point of failure on the critical path, a correctness or security
  hole, or a failure that cascades into a full outage.
- **High** — a real scalability or reliability limit that *will* be hit at the stated target scale
  (the tier that can't scale, the hot key, the missing replica).
- **Medium** — maintainability, cost, or consistency risk; and **over-engineering** (complexity that
  isn't earning its keep — a candidate for *removal*).
- **Low** — hardening and polish.

Note that over-engineering belongs in the findings too: recommending you *remove* an unnecessary
Kafka cluster or un-shard a tiny DB is as valid a finding as adding a missing replica. Right-sizing
cuts both ways.
