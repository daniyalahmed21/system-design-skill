# Diagramming with Eraser (diagram-as-code)

A design is not done until the reader can *see* it. This skill expresses every diagram as
[Eraser](https://eraser.io) diagram-as-code — plain text the reader can paste into
[app.eraser.io](https://app.eraser.io) (or render directly if the Eraser integration is connected;
see the bottom of this file). Diagram-as-code travels in the design doc, diffs in git, and never
goes stale the way an exported PNG does.

**Use the right diagram for the step of the method:**

| Design step | Diagram type | Shows |
|---|---|---|
| 5. High-level design | **Cloud architecture** | the boxes: clients → LB → service tier → data tier + async paths |
| 4. Data model | **Entity-relationship (ERD)** | entities, keys, relationships |
| 6. Deep-dive the hard parts | **Sequence** | the ordering of a tricky flow (fanout, quorum write, auth) |

Keep diagrams **right-sized too** — the architecture diagram should show the components the design
actually has, not every AWS icon that exists. One clear diagram per level beats a wall of boxes.

---

## 1. Architecture diagram (the high-level design — step 5)

Nodes get an `icon`; groups (curly braces) draw boundaries like a VPC, a region, or a service tier;
connections are `>`. Label the important edges.

```eraser
// direction and style
direction right
colorMode pastel

// edge tier
Client [icon: monitor]
CDN [icon: cloudflare]

// service tier (stateless, horizontally scaled)
LB [icon: aws-elastic-load-balancing]
API [icon: aws-ec2, label: "API service (x N)"]

// async path
Queue [icon: aws-sqs]
Worker [icon: aws-lambda]

// data tier
Cache [icon: redis]
DB [icon: aws-rds, label: "Primary + read replicas"]
Blob [icon: aws-s3]

// flows
Client > CDN > LB > API
API > Cache: read-through
API > DB: read/write
API > Queue: enqueue slow work
Queue > Worker
Worker > DB
API > Blob: media
```

Group nodes to show a trust or scaling boundary:

```eraser
Region us-east-1 {
  Service tier {
    LB [icon: aws-elastic-load-balancing]
    API [icon: aws-ec2]
  }
  Data tier {
    DB [icon: aws-rds]
    Cache [icon: redis]
  }
}
LB > API > DB
API > Cache
```

**Connection & arrow types:** `>` arrow · `<` reverse · `<>` bidirectional · `-` solid line ·
`--` dotted · `-->` dotted arrow. Label an edge with `: text`, style it with `[color: green]`.
One-to-many fanout: `API > Worker1, Worker2, Worker3`.

**Directives** (put at top): `direction right|down|left|up`, `colorMode pastel|bold|outline`,
`styleMode shadow|plain|watercolor`. A legend clarifies dotted = async:

```eraser
legend [position: bottom-left] {
  [connection: -->, label: Async]
  [color: red, label: Failure path]
}
```

Icon names follow the provider, e.g. `aws-ec2`, `aws-rds`, `aws-sqs`, `aws-s3`,
`aws-elastic-load-balancing`, `aws-lambda`, plus generic `monitor`, `server`, `database`, `redis`,
`cloudflare`, `user`. When unsure of an exact icon id, use a generic one and label the node.

---

## 2. ERD (the data model — step 4)

Define each entity with fields, marking `pk` / `fk`. Relationship lines carry cardinality.

```eraser
users [icon: user, color: blue] {
  id string pk
  email string
  created_at timestamp
}

posts [icon: file, color: green] {
  id string pk
  author_id string fk
  body text
  created_at timestamp
}

follows {
  follower_id string fk
  followee_id string fk
}

// cardinality:  <  one-to-many   >  many-to-one   -  one-to-one   <>  many-to-many
users.id < posts.author_id
users.id < follows.follower_id
users.id < follows.followee_id
```

Read `users.id < posts.author_id` as "one user has many posts." Put the ERD next to the access
patterns from step 4 — the shape of these relationships is what justifies the SQL-vs-NoSQL choice.

---

## 3. Sequence diagram (a deep-dive flow — step 6)

Columns are participants; `>` is a message. Wrap logic in `loop` / `alt`+`else` / `opt` / `par`,
and use `activate` / `deactivate` to show work in flight. Use this for the 1–3 flows that carry the
real difficulty.

```eraser
Client [color: blue] > API: POST /tweet
activate API
API > DB: INSERT tweet
API > Queue: enqueue fanout
API > Client: 202 Accepted
deactivate API

Queue > FanoutWorker: deliver job
activate FanoutWorker
alt [label: normal user] {
  FanoutWorker > Cache: push to followers' timelines
}
else [label: celebrity (millions of followers)] {
  FanoutWorker > DB: skip fanout — pull at read time
}
deactivate FanoutWorker
```

**Arrows:** `>` sync · `-->` async/return (dotted) · `<` reply. **Blocks:** `loop`, `alt`/`else`,
`opt`, `par`/`and`, `break` — each takes an optional `[label: ...]`.

---

## Rendering & sharing

- **Portable by default.** The fenced `eraser` code blocks above are the deliverable. Anyone can
  paste them into [app.eraser.io](https://app.eraser.io) to get a rendered, editable diagram.
- **Direct rendering (optional).** If an Eraser integration/MCP is connected in the session
  (tools named like `*Eraser*create_diagram` / `create_document`), you may call it to generate the
  diagram and return a shareable link or image alongside the code. Pass the same diagram-as-code.
- **Always include the code** in the design doc even when you also render it — the text is the
  source of truth and keeps the design reviewable in a PR.
