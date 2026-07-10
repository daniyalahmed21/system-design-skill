---
name: adversarial-review
description: Gate a staged change through two independent adversarial reviewers before applying fixes. Use before committing or merging a non-trivial diff.
---
1. Capture the change: `git diff --staged > /tmp/review.diff`. If nothing is
   staged, stop and tell the user to stage the change first.
2. Spawn TWO independent `adversarial-reviewer` subagents in parallel on that
   diff. Give each ONLY the diff path plus, if this is a refactor/port, the
   original source as ground truth. Do NOT pass either reviewer your own
   reasoning or the other reviewer's output.
3. Collect both bug lists and dedupe them into one list.
4. Present the deduped list to the user and ask whether to apply fixes yourself
   (main session) or delegate to the `fixer` subagent.
5. After fixes are applied, if any fix touched logic, re-stage and loop back to
   step 1 on the new diff. Otherwise report done.

Rules: reviewers never edit; the fixer never re-reviews. Keep the roles separate.
