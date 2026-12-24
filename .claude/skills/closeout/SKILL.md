---
name: closeout
description: Close out a goal. Builds CLOSEOUT.md with per-requirement evidence and a runbook; after approval writes untracked PR notes.
disable-model-invocation: true
argument-hint: [optional: "approved" to write PR notes]
---

Close out the goal in the current worktree. Argument: `$ARGUMENTS`.

**Stage 1 — closeout (default):**
1. Confirm every increment in `INC-INDEX.md` is done. If not, list what's missing and stop.
2. Write `CLOSEOUT.md`: for each `R#`, status (met / partially / not met) with evidence (commit SHAs, test output, files); deviations from plan with links to `DECISIONS.md`/`REPLAN.md`; and a **runbook**: exact commands, in order, so the user can reproduce the tests and results. Actually run the runbook and paste real output; note anything that didn't pass.
3. Update `STATUS.md` (awaiting closeout approval). Commit as `Closeout: NN-SLUG` and push. **Stop.**

**Stage 2 — PR notes (only after the user approves the closeout, i.e. `approved` argument or explicit instruction):**
1. Record the approval in `STATUS.md` (last approval: closeout, with today's date) and `DECISIONS.md`. Write `artifacts/pr-notes/PR-<slug>.md` at the repo root of the worktree: title, target repo and base branch (`dev` here, or the other repo's integration branch for a cross-repo goal), summary, what changed and why, requirement coverage, how to test (from the runbook), risks, and follow-ups.
2. Ensure `artifacts/` is in `.gitignore` and that nothing under it is staged.
3. Do not open the PR or merge. Tell the user where the notes are.
