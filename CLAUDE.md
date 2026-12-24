# Development workflow

Human-in-the-loop, goal-driven workflow. Claude never advances a phase on its own.

## Phases (in order)

`bootstrap → research → architecture → plan → implement → closeout`

Each phase is a slash command in `.claude/skills/`. Each produces documents in the goal folder, then **stops and waits**.

**Gate rule:** a phase starts only when the user says so (e.g. "bootstrap approved, research" or by typing the slash command). Finishing a phase's documents is never permission to start the next phase. While a phase is open, keep iterating on its documents until the user approves.

**Recording approvals:** approval is the user invoking the next phase's skill (or saying "approved" for closeout). That next skill writes the approval into `STATUS.md` and `DECISIONS.md` as its first step. Nothing else records approvals, and no skill refuses to run because an approval is missing; it refuses only if the previous phase's document doesn't exist.

## Goal layout

Every goal lives in `docs/NN-SLUG/`:

```
docs/NN-SLUG/
  README.md        # BLUF, label, branch, status summary
  PLAN-00.md       # overall purpose, requirements (R1, R2, ...), non-goals
  STATUS.md        # current phase, last approval, open questions (update at every phase change)
  DECISIONS.md     # dated log of decisions and course changes
  RESEARCH.md
  ARCH.md
  INC-01.md ...    # one file per increment
  REPLAN.md        # only if implement ejected
  CLOSEOUT.md
```

- `NN` is a two-digit counter, one greater than the highest `NN` found in `docs/` on the current branch **and** on every `origin/*` branch (fetch first). It records the order goals were created.
- If someone else already holds the same `NN`, that is fine; do not renumber. Add a developer tag only if the user asks (e.g. `04-DEV-02-SLUG`).
- `SLUG` is the label after the slash, uppercased: `task/system-metrics` → `SYSTEM-METRICS`.

## Branches and worktrees

- Branch name is the label as given: `task/system-metrics`. Create it locally and push upstream with tracking at bootstrap.
- `dev` is the integration branch: goal branches start from `origin/dev` and their PRs target `dev`. `main` is only updated by promoting `dev` through a PR.
- Each goal gets its own worktree at `../dev-test-wt/NN-SLUG` so goals can run in parallel. Do the goal's work there, never in the primary checkout.

## Goals that deliver to another repo

When a goal's deliverable belongs in a different repo (e.g. `kccourter/kalman`):
- Clone it as a sibling of the worktree (`../<name>`), outside this repo. Never nest it inside the worktree.
- Work on a branch there cut from that repo's own integration branch (check its default branch; don't assume `dev`). Never commit or push to that repo's default branch.
- This repo's goal folder holds the docs and evidence; the other repo holds the code. Record the clone path, branch and base in `DECISIONS.md`.
- PRs go against that repo's integration branch. Opening them still needs the user's go-ahead.

## Requirements traceability

`PLAN-00.md` numbers requirements `R1…Rn`. Research, architecture, increments and closeout evidence all cite the `R#` they serve. Anything not tied to an `R#` is scope creep: flag it.

## Implement rules

- One increment at a time, in plan order, respecting declared dependencies.
- Complete an increment → commit with exactly: `Increment 0x: <one-line summary>` → report → pause for the user before the next.
- If the plan cannot be implemented or a new question appears: **stop, do not improvise.** Write `REPLAN.md` (what broke, which phase to re-enter, which transitive-dependent increments are shelved) and wait.

## Closeout and PR notes

- `CLOSEOUT.md`: evidence per `R#` plus a runbook the user can run to prove the results.
- Only after the user approves closeout: write PR notes to `artifacts/pr-notes/PR-<slug>.md`. `artifacts/` is untracked and never committed. The notes state the PR's target repo and base branch (`dev` for this repo; the other repo's integration branch for cross-repo goals).

## Conventions

- Record every non-obvious decision, and every user redirect, in `DECISIONS.md` with a date.
- Keep `STATUS.md` current so a cold session can resume from the goal folder alone.
- Always work on a branch (a goal worktree, or a `chore/` branch for repo setup). Never commit or push to `main` or `dev`. Never merge. Never force-push. Pushing the working branch is fine.
- Don't use agents to implement. Subagents are read-only helpers (`researcher`, `reviewer`).
