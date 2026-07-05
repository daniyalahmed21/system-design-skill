# Case Studies — Classic Designs as Pattern Templates

Each design below is compressed to what transfers: the **core insight** (the one idea that makes it
work), the **technique**, and the **gotchas**. Use them as templates — when a new problem rhymes with
one of these, you already know the shape of the answer. Do *not* recite these as canned answers; adapt
to the actual requirements and scale in front of you.

---

## URL shortener → *ID generation + base conversion + read cache*

- **Insight:** shortening is just "assign a unique ID, encode it compactly." The hard sub-problem is
  the distributed unique ID, not the string.
- **Technique:** generate a globally unique ID → **base-62** encode `[0-9a-zA-Z]` → that's the short
  code. Length is *derived*: smallest n with 62ⁿ ≥ total URLs (365B → n=7). Store `{id, short, long}`
  in a relational DB; the read path is redirect-heavy (10:1) so **cache `short→long`**. Alternative:
  hash the long URL + resolve collisions (fixed length, needs a **bloom filter** to cheaply check
  existence, but must handle collisions).
- **Redirect semantics:** **301** (permanent) offloads your servers but loses click analytics; **302**
  (temporary) routes every hit through you for analytics. A real trade-off.
- **Gotchas:** base-62 of sequential IDs is guessable (add randomness if enumeration matters);
  per-request existence checks are expensive without a bloom filter.

## Web crawler → *BFS frontier with politeness + freshness + dedup*

- **Insight:** the web is a graph; crawling is BFS, but a naive FIFO floods single hosts and ignores
  page importance.
- **Technique:** a **URL Frontier** = **front queues** (prioritize by PageRank/traffic/freshness) →
  **back queues** (one per host, one worker each, with a per-host delay = **politeness**). Dedup at
  two levels: **content-seen** (hash the page — ~29% of the web is duplicate) and **URL-seen** (bloom
  filter). Cache DNS (a real bottleneck). Store HTML on disk (PB scale), hot pages in memory.
  Distribute crawlers with **consistent hashing**; checkpoint state to resume.
- **Gotchas:** **spider traps** (infinite URL depth) → cap URL length / manual filters; dynamic
  JS-rendered links → server-side render before parsing; robots.txt (cache it); short timeouts to skip
  slow hosts.
- **Transfers to:** any large-scale distributed work queue with fairness + dedup + resumability.

## Notification system → *per-channel queues decouple fragile third parties*

- **Insight:** the notification server's job is to hand a payload to a flaky third party (APNS/FCM/
  Twilio/SendGrid) — so isolate each channel behind its own queue so one provider's outage can't stall
  the others.
- **Technique:** notification server validates → fetches template/metadata → enqueues to a **per-
  channel queue** (iOS/Android/SMS/email) → **workers** call the provider. Store device tokens
  (1 user → many devices). **Reliability:** persist every notification (log DB) + **retry with DLQ**;
  delivery is **at-least-once**, so **dedupe by event ID**; honor per-channel **opt-out**; **frequency-
  cap**; monitor **queue depth** (backlog → add workers).
- **Gotchas:** exactly-once is impossible → design for duplicates; provider availability varies by
  region (FCM blocked in China → pluggable providers); notifications may be delayed/reordered but must
  never be lost.
- **Transfers to:** any fan-out-to-external-services system (webhooks, email campaigns, event delivery).

## News feed → *fanout: push vs pull vs hybrid (the celebrity problem)*

- **Insight:** the whole design is one decision — do you pre-compute each user's feed at **write** time
  or assemble it at **read** time? Neither is universally right.
- **Technique:**
  - **Fanout-on-write (push):** on publish, write the post ID into every follower's feed cache. **Fast
    reads**, but a user with millions of followers causes a write storm (**hotkey**), and you waste
    work pre-computing feeds for inactive users.
  - **Fanout-on-read (pull):** assemble the feed on load by pulling recent posts from followees. No
    write storm, no wasted work — but **slow reads**.
  - **Hybrid (the answer):** **push for normal users** (fast reads for the majority), **pull for
    celebrities** (followers fetch their posts on read) — this defuses the celebrity write storm.
  - Feed cache stores **only IDs** (hydrate user/post objects from other caches at read time); cap feed
    length. Fanout runs through a **queue + workers**, reading the friend graph from a **graph DB**.
- **Gotchas:** filter muted/hidden/selective-share during fanout, not publish; hydration needs several
  cache lookups; consistent hashing to spread the load.
- **Transfers to:** any "deliver an event to N subscribers" problem — activity feeds, timelines,
  notifications-at-scale. The push/pull/hybrid decision recurs constantly.

## Chat system → *WebSocket + stateful connection servers + local message IDs*

- **Insight:** the server must **push** to clients, which HTTP can't do well — so the chat tier is the
  one **stateful** service (each client holds a persistent connection to a specific server).
- **Technique:** **WebSocket** for bidirectional real-time (send *and* receive). Everything else
  (auth, profile, discovery) stays stateless HTTP. **Service discovery (ZooKeeper)** picks the best
  chat server per client. Message flow: sender → chat server → ID generator → sync queue → **KV store**
  (huge message history, long-tail access) → recipient's chat server pushes it (or push-notification
  if offline). **Message ordering** uses a **local sequence number per channel** (not a global ID, and
  never `created_at` — timestamps tie). Multi-device via a per-device `cur_max_message_id` pointer.
  **Presence** via heartbeats (mark offline only after a missed-heartbeat window) fanned out pub/sub.
- **Gotchas:** presence fanout is O(members) — too costly for huge groups (fetch on-demand instead);
  write-fanout-to-inbox works for small groups only; connection-memory management is the scaling limit;
  on server crash, discovery reassigns clients.
- **Transfers to:** any real-time bidirectional system (collaboration, multiplayer, live dashboards,
  presence).

## Search autocomplete → *trie with cached top-k per node, built offline*

- **Insight:** prefix-ranked top-k in <100ms can't be a SQL `ORDER BY … LIMIT` at query time — you
  precompute it into the data structure.
- **Technique:** a **trie** where each node caches its **top-k** most-frequent completions → lookup is
  find-prefix-node (O(1) with a length cap) + return cached list (O(1)). Build the trie **offline/
  batch** (analytics logs → aggregators → weekly rebuild → Trie DB → Trie Cache) because top
  suggestions change slowly and per-query updates would be too slow. **Shard the trie by prefix** with
  a **shard-map manager** to balance skew (far more words start with "c" than "x").
- **Gotchas:** the per-keystroke request multiplier explodes QPS (24k→48k peak) → serve entirely from
  in-memory cache; weekly rebuild means trending terms lag (needs stream processing for real-time);
  node updates must propagate top-k to all ancestors; filter layer for unsafe suggestions.
- **Transfers to:** any read-dominant "precompute the answer, serve from memory" system (typeahead,
  ranking, leaderboards).

## YouTube / video → *blob storage + CDN + transcoding DAG; egress is the real problem*

- **Insight:** estimation reveals the design driver is **CDN egress cost** (~$150k/day), not storage or
  compute — so the architecture optimizes economics.
- **Technique:** upload → **original blob storage** → **transcoding pipeline** (a **DAG** of tasks:
  inspect, encode to multiple resolutions/codecs, thumbnail, watermark; split video into **GOP** chunks
  for parallelism) → **transcoded blob storage** → **CDN**. Playback **streams from the nearest CDN
  edge** via adaptive protocols (**MPEG-DASH/HLS**) so quality adapts to bandwidth. **Pre-signed upload
  URLs** let clients upload directly and securely. Decouple pipeline stages with **queues** for
  parallelism.
- **Cost tricks (the actual deep-dive):** serve only **popular** videos from CDN (long-tail from
  cheaper storage); **encode on-demand** for cold/short videos instead of pre-encoding every format;
  don't distribute region-local videos globally; at huge scale, build your own CDN + ISP peering
  (Netflix Open Connect).
- **Gotchas:** resumable GOP-chunk upload after network failure; old clients can't split → server-side
  split; adaptive switching on mobile; takedowns at inspection.
- **Transfers to:** any large-media or heavy-async-processing system where **bandwidth/compute
  economics** dominate the design.

## Google Drive / file sync → *block storage + delta sync + dedup + long polling*

- **Insight:** never move a whole file when a few blocks changed — sync the **delta**, and de-duplicate
  identical blocks to cut the 500 PB storage bill.
- **Technique:** split files into **blocks** (~4MB), each hashed and stored independently in cloud
  storage; **block servers** chunk/compress/encrypt and upload **only changed blocks** (**delta
  sync**). Metadata (users/files/versions/blocks) in a **relational DB** (strong consistency: everyone
  must see the same file state → invalidate cache on write). **Notification service** uses **long
  polling** (server→client, infrequent, unidirectional — WebSocket would be overkill) to tell other
  clients to pull changes; offline clients drain a backup queue on reconnect. **Storage cost:** block
  **dedup**, **version caps**, **cold-storage tiering** (Glacier).
- **Gotchas:** resumable upload for large files; **conflict resolution** = first-write-wins, loser gets
  a conflict copy to merge (true collaborative editing is a different, harder problem — OT/CRDT);
  notification-server crash → reconnection storm.
- **Transfers to:** any sync/backup system, and anywhere bandwidth or storage cost dominates.

## Distributed key-value store → *the reference AP system (consistent hashing + quorum + gossip)*

- **Insight:** this is Dynamo/Cassandra — the canonical assembly of every distributed-data technique.
  It's the template for "highly available, horizontally scalable storage."
- **Technique:** partition with **consistent hashing** (+ virtual nodes) → replicate to the next **N**
  nodes clockwise (across DCs) → tune **quorum N/W/R** for the consistency/latency you want (W+R>N for
  strong) → resolve concurrent writes with **vector clocks** → detect failures with **gossip** →
  survive blips with **sloppy quorum + hinted handoff** → repair replicas with **Merkle-tree
  anti-entropy** → store on an **LSM engine** (commit log → memtable → SSTable, bloom filter on read).
  Fully decentralized: every node is equal, **no SPOF**.
- **Feature → mechanism map:** horizontal scale → consistent hashing; HA → replication + multi-DC;
  tunable consistency → N/W/R; temporary failure → hinted handoff; permanent failure → Merkle
  anti-entropy; membership → gossip; write conflicts → vector clocks.
- **Transfers to:** understanding *any* AP datastore, and knowing which knob to reach for when a
  requirement changes.

---

## How to use these

When a new problem lands, ask **which template it rhymes with**: fan-out to subscribers → feed;
real-time bidirectional → chat; precompute-and-serve-from-memory → autocomplete; heavy media/async →
video; sync/dedup → Drive; protect an API → rate limiter; highly-available storage → KV store. Then
adapt the shape to the *actual* requirements and scale — the value is the pattern, not the specifics.
