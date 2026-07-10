---
name: wiki-sync
description: Generate and maintain a docs wiki for this repository. Use when asked to create, update, or sync the codebase wiki/documentation. Uses git history to update only what changed since the last run.
---

# Wiki Sync

Maintain the repository's documentation so it stays current with the codebase. Work **inside the
repo's existing `docs/` tree - a single flat folder. Never create a nested `docs/wiki/` folder**
(a second doc tree competing with `docs/` causes drift). `docs/README.md` is the single index +
code map; the topic docs live beside it.

Every repo this skill touches should end up with the SAME shape (the spine below), so a human or a
coding agent always knows where to look. Consistency across repos is a primary goal.

## Structure

Flat `docs/` only. Lowercase, kebab-case filenames. Two layers:

### The spine (always present)

- `docs/README.md` - the entry point. Must contain, in order:
  1. One-line statement of what the project is + the stack.
  2. A links section listing every topic page with a one-line description.
  3. A **"Code map - where things live"** table (precise dir/file -> responsibility).
  4. A key environment variables table (names + purpose only; never values or secrets).
- `docs/.wiki-state.json` - incremental-sync state (see [State](#state)).

### Canonical topic pages (create ONLY when that subsystem actually exists)

Use these standard filenames so repos stay uniform. Do NOT create a page for a subsystem the repo
does not have - an empty stub is worse than an absent page.

- `architecture.md` - components, request/data flow, module boundaries, key decisions.
- `data-model.md` - entities/tables/migrations/schema ownership (repos with a datastore).
- `integrations.md` - upstream/downstream services, external APIs, message queues/events, auth.
- `development.md` - local setup, running, scripts, testing, and gotchas.

Anything more specific is a **domain page**: one concept per page, kebab-case, descriptive name
(e.g. `frontend-graphql-data-layer.md`, `contract-signing-flow.md`). Prefer fewer, larger pages over
many stubs.

### Page template (every page follows it)

1. `# Title` and a one-line purpose sentence.
2. An "At a glance" bullet summary (3-6 bullets).
3. Body sections. **Every non-trivial claim cites a real path**, ideally `file:line`.
4. A "where things live" table where it aids navigation.
5. A short "verified against source" note (commit sha or date). Never invent behavior; if something
   is unverified, say so.

## State

Run state lives in `docs/.wiki-state.json`:
{ "lastHead": "<commit sha>", "updatedAt": "<ISO date>" }

(If a legacy `docs/wiki/.state.json` exists from an older run, migrate it: read its `lastHead`,
write `docs/.wiki-state.json`, and fold any `docs/wiki/*.md` content into `docs/` before deleting
the nested folder.)

## Workflow

1. Read `docs/.wiki-state.json`. If it does not exist, this is a FIRST RUN.

2. FIRST RUN - check whether `docs/` already has a documentation system:

   a. **Docs already exist** (topic docs, a README index, or a REFERENCE): DO NOT duplicate them.
      - Treat the existing docs as the source of truth.
      - Ensure the spine exists: a `docs/README.md` with the four required sections above (index +
        code map + env table), and reconcile existing topic docs toward the canonical names where it
        is low-risk (link them from README regardless; do not rename aggressively if it breaks links).
      - Respect any doc conventions the repo already mandates (e.g. an update order in the repo's
        own README, or a "keep docs in sync" rule) - follow them, don't invent a parallel scheme.

   b. **No docs exist**: create a flat `docs/` with the spine (`README.md` + `.wiki-state.json`) and
      one canonical or domain page per subsystem that actually exists. Every page follows the page
      template. Never nest. Base every claim on actual code you read. Never invent behavior.

3. UPDATE RUN:
   - Run: git log --oneline --name-only <lastHead>..HEAD
   - Run: git diff --stat <lastHead>..HEAD
   - If there are no new commits, report "docs already current" and STOP.
     Do not rewrite pages that aren't affected.
   - For each changed area, read the relevant diffs (and the source file when the diff is
     ambiguous) and update **only the affected existing docs**: the topic doc that owns that
     concept, the code map in `docs/README.md` if a file moved/was added/removed, and any
     schema/migration or flow doc the change touches. Remove docs for deleted code.
   - If a genuinely new subsystem appeared, add a page using the canonical name (or a domain page)
     and link it from `docs/README.md`.
   - If the repo mandates an update order, follow it (e.g. business-logic -> field-mapping ->
     technical -> README).

4. After any run that changed doc content, write `docs/.wiki-state.json` with the current HEAD
   (git rev-parse HEAD) and timestamp.

5. Ensure CLAUDE.md contains this block (append if missing):

   ## Codebase docs
   Before working on this repo, read docs/README.md - the documentation index and code map -
   and follow its links for current architecture and conventions.

## Rules

- Never read .env files or secrets. Env tables list variable names + purpose only, never values.
- Stay inside the repository root.
- One flat `docs/` tree - no nested wiki folder.
- Lowercase kebab-case filenames; the spine (`README.md` + `.wiki-state.json`) is always present.
- Canonical pages (`architecture`/`data-model`/`integrations`/`development`) only when the subsystem
  exists. No empty stubs.
- Every page follows the page template; every non-trivial claim cites a real path.
- Document for both humans and coding agents: precise file paths, no fluff.
- If a diff is ambiguous, read the actual source file rather than guessing. Never invent behavior.
- Prefer strengthening the repo's existing docs over adding a parallel layer.
