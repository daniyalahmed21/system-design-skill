# Data & Consistency — Storage, Replication, Sharding, and Distributed Correctness

Where the data lives and how consistent it is are the highest-leverage decisions in a design. This
file covers the storage choice, how to scale the data tier, and the distributed-systems machinery
(CAP, quorum, versioning, failure handling) you need when a single database is no longer enough. For
detailed schema, index, normalization, and migration work, hand off to the **`database-design`** skill
— this file is about the *systems-level* data decisions.

---

## Choosing the store — SQL vs the four NoSQL families

**Default to a relational database (SQL).** MySQL/PostgreSQL with a good schema, indexes, replication,
and a cache serves the overwhelming majority of systems to large scale. Reach for NoSQL only when a
specific access pattern demands it — derive the choice from the read/write patterns, not from fashion.

**Relational (SQL)** — tables/rows, joins, ACID transactions. Choose when you have structured data
with relationships, need joins, or need transactional integrity (money, orders, anything where a
half-write is unacceptable). This is the safe default.

**NoSQL — reach for it when** you need very low latency, unstructured/schema-flexible data, no joins,
or a truly massive volume that won't fit one machine. Four families:
| Family | Examples | Fits |
|---|---|---|
| **Key-value** | DynamoDB, Redis | Simple point lookups by key; caches, sessions, high-throughput blobs |
| **Document** | MongoDB, CouchDB | Self-contained JSON-ish objects; flexible schema; per-document access |
| **Column / wide-column** | Cassandra, HBase | Huge write volume, time-series, append-heavy; access by partition key |
| **Graph** | Neo4j | Rich relationships traversed as edges (social graph, recommendations) |

**Mixed storage is normal.** A chat system keeps profiles/settings in SQL and the enormous message
history in a KV store; a feed keeps the friend graph in a graph DB and posts in a document/KV store.
Match each dataset to its access pattern.

---

## Scaling the data tier (in order — this is a ladder)

1. **Indexes & query tuning** first — most "slow DB" problems are a missing index (→ `database-design`).
2. **Read replicas** — writes to primary, reads to replicas. Fixes read-bound load; most apps are
   read-heavy. Gives reliability + HA. (Replica lag → readers can see slightly stale data; route
   reads that need freshness to the primary.)
3. **Cache** in front (`building-blocks.md`) — absorb the repeated reads before scaling the DB
   further.
4. **Vertical scale** the primary — a bigger box (up to ~24 TB RAM on RDS) buys real time. Cheaper in
   complexity than sharding; use it.
5. **Sharding (horizontal)** — only when write volume or data size exceeds one primary. Split data
   across shards by a **shard key** (`user_id % N`, or via consistent hashing).
   - **Resharding**: filling/skewed shards → change the mapping and migrate. Use **consistent
     hashing** to minimize movement.
   - **Celebrity/hotspot**: hot keys overload one shard → dedicated shards or finer partitioning.
   - **Cross-shard joins**: not feasible → **denormalize** so queries hit a single shard.

Sharding is the **last** rung because it forfeits joins, transactions across shards, and operational
simplicity. Exhaust 1–4 first.

---

## Replication models

- **Primary/replica (master/slave)**: one writer, many readers. Simple, read-scaling, the common
  case. Failover promotes a replica (may lag).
- **Multi-primary (multi-master)**: multiple writers → write availability but **write conflicts** you
  must resolve (last-write-wins, vector clocks, CRDTs).
- **Quorum-based (leaderless)**: no single primary; reads/writes go to a quorum of replicas
  (Dynamo/Cassandra style — see below).
- **Sync vs async replication**: synchronous = no data loss on failover but higher write latency;
  asynchronous = fast writes but a failover can lose the last un-replicated writes. Pick per
  durability requirement.

---

## CAP theorem — the choice you can't avoid

During a **network partition** you can keep at most two of Consistency, Availability, Partition
tolerance. Partitions are unavoidable in a distributed system, so **P is mandatory** — the real choice
is **C vs A during a partition**:

- **CP (consistency + partition tolerance)** — during a partition, **refuse operations** rather than
  serve stale/divergent data. Choose when correctness is non-negotiable (bank balance, inventory
  count, anything financial).
- **AP (availability + partition tolerance)** — during a partition, **keep serving** (possibly stale)
  and reconcile when the partition heals. Choose when availability matters more than momentary
  freshness (feeds, likes, presence, shopping-cart adds).
- **CA** — not achievable in a real distributed system (you can't opt out of partitions).

Most large user-facing systems lean **AP with eventual consistency**, carving out **CP islands** for
the few operations that truly need it (payment, not the like button).

---

## Consistency models

- **Strong** — every read returns the latest write; no client ever sees stale data. Usually costs
  availability/latency (must coordinate replicas). Use for money, uniqueness constraints, "did my
  save persist?"
- **Weak** — a read may not see a recent write.
- **Eventual** (a form of weak) — given no new writes, all replicas converge. The default for AP
  systems (Dynamo, Cassandra). Readers may briefly see stale data; the app (or the read path)
  reconciles.

State the model *per operation*, not per system. "The feed is eventually consistent; the payment path
is strongly consistent" is a mature answer.

---

## Quorum consensus (N / W / R)

For replicated leaderless stores, tune consistency vs latency with three numbers:
- **N** = number of replicas.
- **W** = write quorum — a write succeeds once **W** replicas acknowledge.
- **R** = read quorum — a read waits for **R** replicas to respond.

Key relationships:
- **W + R > N ⇒ strong consistency** — the read and write sets overlap on at least one replica that
  has the latest value. Typical: **N=3, W=2, R=2**.
- **W=1, R=N** → fast writes, slow reads. **R=1, W=N** → fast reads, slow writes.
- **W + R ≤ N** → no strong-consistency guarantee (favor availability/latency).
- Note **W=1 does not mean one copy** — data still replicates to all N; the coordinator just returns
  after 1 ack.

The coordinator is a proxy between client and replicas that enforces the quorum. This is the knob that
lets one store span from "fast and eventually consistent" to "slower and strongly consistent" by
config.

---

## Versioning & vector clocks (resolving concurrent writes)

In an AP store, two clients can write the same key on different replicas → conflicting versions with
no clear winner. **Vector clocks** detect and localize the conflict.

- A vector clock is a set of `[server, counter]` pairs on a data item: `D([S1,v1],[S2,v2],…]`.
- On write at server Sᵢ: if `[Sᵢ, vᵢ]` exists, increment vᵢ; else add `[Sᵢ, 1]`.
- **Ancestor (no conflict):** X is an ancestor of Y if every counter in X ≤ the matching counter in
  Y → Y simply supersedes X.
- **Sibling (conflict):** if any counter in Y is *less* than in X (and vice versa), they're concurrent
  → conflict. The client (or a merge function / CRDT / last-write-wins) must reconcile, then write
  back a version that descends from both.
- **Cost:** clients must implement reconciliation; the `[server,counter]` set can grow, so
  implementations cap its length and drop the oldest pairs (rarely a problem in practice).

Use when you chose AP + leaderless replication and must not silently drop a concurrent write. If your
domain tolerates last-write-wins, that's simpler — right-size the conflict strategy too.

---

## Handling failure in a distributed data store

- **Failure detection — gossip protocol:** each node holds a membership list of `(node, heartbeat
  counter)`, periodically increments its own counter and gossips to random peers who propagate it. A
  node whose heartbeat stops advancing past a threshold is marked down (require ≥2 independent sources
  before declaring a node dead). Decentralized, scales far better than all-to-all pings.
- **Temporary failures — sloppy quorum + hinted handoff:** instead of a strict quorum that would
  block, pick the first W/R *healthy* nodes on the ring. A substitute node temporarily accepts writes
  for a down node and **hands the data back** when it recovers. Keeps writes available through blips.
- **Permanent failures — anti-entropy with Merkle trees:** to sync divergent replicas cheaply, build
  a **Merkle tree** (leaves hash buckets of keys; parents hash children). Compare roots: equal →
  identical; differ → recurse to localize exactly which buckets differ and sync only those. Data
  transferred is proportional to the *difference*, not the dataset (e.g. ~1000 keys/bucket for 1B
  keys). This is how Dynamo/Cassandra repair replicas.
- **Datacenter outage:** replicate across multiple DCs so a full-DC loss still serves from another.

---

## Storage engine internals (why writes are fast)

Two dominant on-disk designs — know which your DB uses, it explains its performance:
- **LSM-tree (log-structured merge)** — used by Cassandra, HBase, RocksDB, LevelDB. Write path:
  append to a **commit log** (durability) → write to an in-memory **memtable** → when full, flush to
  an immutable sorted **SSTable** on disk; SSTables compact in the background. Read path: memtable →
  **bloom filter** (tells which SSTables *might* hold the key, avoiding scanning all of them) → read
  the candidate SSTables. **Optimized for high write throughput** (all writes are sequential appends).
- **B-tree / B+-tree** — used by most relational DBs (Postgres, MySQL/InnoDB). Update-in-place,
  balanced tree; excellent for reads and range scans, strong for mixed read/write, transactional.

Rule of thumb: **write-heavy, append-mostly → LSM (wide-column/KV). Read-heavy with joins and
transactions → B-tree (relational).**

---

## Putting it together — the data-tier decision flow

1. Structured with relationships / transactions? → **SQL**, and stay there as long as you can.
2. Read-bound? → **indexes → cache → read replicas**, in that order.
3. Specific NoSQL access pattern (massive writes, point-lookup blobs, graph traversal, flexible docs)?
   → the matching **NoSQL family**, for *that dataset only*.
4. Beyond one primary's write/size capacity? → **shard** (consistent hashing), accept denormalization.
5. Multi-node correctness needed? → decide **CP vs AP per operation**, set **N/W/R**, choose a
   **conflict strategy**, and plan **failure handling** (gossip, hinted handoff, anti-entropy).

Every added layer is a cost (a new failure mode, a new consistency question). Take them in order, and
only as far as the estimates from `design-method.md` require.
