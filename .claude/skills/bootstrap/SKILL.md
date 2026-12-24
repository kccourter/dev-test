---
name: bootstrap
description: Start a new goal. Creates branch, worktree, and docs/NN-SLUG with README, PLAN-00, STATUS, DECISIONS.
disable-model-invocation: true
argument-hint: <label e.g. task/make-x> "<bottom-line-up-front outcome paragraph>"
---

Bootstrap a goal. Arguments: `$ARGUMENTS` — a label (like `task/make-x`) and a BLUF paragraph describing the desired outcome. If either is missing, ask for it and stop.

1. `git fetch --all --prune`. Find the highest `NN` among `docs/NN-*` on the current branch and on every `origin/*` branch (`git ls-tree -d --name-only origin/<b> docs/`). New number = max + 1, zero-padded to 2 digits (01 if none).
2. SLUG = label after the slash, uppercased. Goal folder = `docs/NN-SLUG`.
3. Create the branch `<label>` from up-to-date `origin/dev` (the integration branch) in a new worktree: `git worktree add --no-track -b <label> ../dev-test-wt/NN-SLUG origin/dev` (`--no-track` so the new branch doesn't inherit `origin/dev` as its upstream). Work in that worktree from here on. Push with upstream tracking: `git push -u origin <label>`.
4. In the worktree, create:
   - `README.md` — title, label, branch, BLUF, link list to the other docs, current phase.
   - `PLAN-00.md` — purpose, numbered requirements `R1…Rn` (testable statements derived from the BLUF), non-goals, open questions. Mark inferred requirements as "(inferred — confirm)".
   - `STATUS.md` — phase: bootstrap (awaiting review), last approval: none.
   - `DECISIONS.md` — header and first entry for bootstrap.
5. Commit as `Bootstrap NN-SLUG` and push.
6. Report the paths and the requirements you drafted, list your open questions, and **stop**. Do not start research.
