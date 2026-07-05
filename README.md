# System Design Skill

A [Claude Code](https://claude.com/claude-code) skill for designing and reviewing backend / distributed systems **end-to-end, at a staff/principal level** — right-sized for their actual scale, neither over-engineered nor fragile.

> Good design is not about knowing the fanciest technique — it's about choosing the **minimum set of moving parts** that meets the requirements at the expected scale, with a clear upgrade path when scale changes. Sharding a table with 10k rows is a bug. A single box holding the only copy of the data is also a bug. This skill produces the design in between.

## What it does

When Claude has this skill installed, it triggers automatically whenever you're doing system-design work — even if you never say "system design." For example:

- "Design a URL shortener / chat / news feed / notification system"
- "How should I architect this service?"
- "Will this scale?" / "Why is this slow?"
- "Should this be a queue or a cron?"
- "Estimate the capacity for X users"
- "Review this architecture for scalability and cost"

It runs in one of **two modes**:

- **Design mode** — greenfield. Walks a disciplined method top-to-bottom (scope → back-of-envelope estimation → API → data model → high-level design → deep-dive the hard parts → bottlenecks → trade-offs) and produces a design doc.
- **Review mode** — audits an existing architecture, maps it onto the building blocks, and returns a prioritized findings list grounded in your actual system.

The core discipline is the **right-sizing rule**: for every component added, name the bottleneck it removes, its cost, and the simpler thing that still meets the requirement at this scale.

Designs come out **visual**: the skill expresses the architecture, data model, and hard flows as [Eraser](https://eraser.io) diagram-as-code (cloud-architecture, ERD, and sequence diagrams) and renders them through the connected Eraser MCP so every design ships with real diagrams.

> **See it in action:** [`examples/url-shortener.md`](examples/url-shortener.md) — a full sample design produced by the skill. Its architecture diagram, rendered with Eraser:

![URL shortener architecture — rendered with Eraser](examples/images/url-shortener-architecture.png)

## What's inside

```
skill/
├── SKILL.md                          # entry point: the method, right-sizing rule, problem→technique table
└── references/
    ├── design-method.md              # estimation cheat-sheet + worked back-of-envelope examples
    ├── scaling-playbook.md           # zero → millions: the exact evolution of an architecture
    ├── building-blocks.md            # LB, caching, CDN, queues, rate limiting, consistent hashing, IDs
    ├── data-and-consistency.md       # SQL vs NoSQL, replication, sharding, CAP, quorum, storage engines
    ├── case-studies.md               # classic designs distilled to insight → technique → gotchas
    ├── right-sizing.md               # the anti-over/under-engineering framework + scale ladder
    ├── diagramming-eraser.md         # Eraser diagram-as-code: architecture, ERD & sequence syntax
    └── design-doc-template.md        # output format for designs and for reviews

examples/
└── url-shortener.md                 # a full sample design produced by the skill
```

## Requirements

- **[Claude Code](https://claude.com/claude-code)** — the skill runs here.
- **An [Eraser](https://eraser.io) account** (free tier works) — **required**. The skill renders its
  architecture, ERD, and sequence diagrams through the Eraser MCP, so a connected Eraser account is
  part of the setup, not an optional extra.

### Connect the Eraser MCP to Claude Code

Recommended — remote server with OAuth (opens a browser to authorize your Eraser account):

```bash
claude mcp add --transport http --scope user eraser https://app.eraser.io/api/mcp
```

Then run `/mcp` inside Claude Code and choose **eraser → Authenticate** to complete the OAuth flow.
`--scope user` makes it available in every project; drop it to scope the server to the current repo.

Alternative — local server with an API key (get the key from Eraser → account settings):

```bash
claude mcp add eraser -- npx -y @eraserlabs/eraser-mcp
# set ERASER_API_KEY in the environment
```

Verify with `claude mcp list` — `eraser` should report **✔ Connected**.

## Installation

### Claude Code (personal skill)

Copy the `skill/` contents into a `system-design` folder under your Claude skills directory:

```bash
# macOS / Linux
mkdir -p ~/.claude/skills/system-design
cp -r skill/* ~/.claude/skills/system-design/
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.claude\skills\system-design"
Copy-Item -Recurse skill\* "$HOME\.claude\skills\system-design\"
```

### Project skill

Place it under a repo's `.claude/skills/system-design/` to share it with everyone working in that project.

Once the skill files are in place **and the Eraser MCP is connected** (see [Requirements](#requirements)), Claude picks the skill up automatically — no further configuration needed.

## License

[MIT](LICENSE) — use it, fork it, adapt it. Attribution appreciated.
