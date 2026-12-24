---
name: implement
description: Implement approved increments one at a time with standardized commits; ejects to REPLAN.md on any blocker.
disable-model-invocation: true
argument-hint: [optional: INC-0x to run, default next unfinished]
---

Run the implementation phase for the goal in the current worktree. Target increment: `$ARGUMENTS` (default: the next unfinished increment whose dependencies are done). The first time this runs for a goal, invoking it is the user's approval of the plan: record it in `STATUS.md` (last approval: plan, with today's date) and `DECISIONS.md`. If no `INC-*.md` files exist, planning hasn't run: say so and stop. On later runs (after a pause or a replan) don't re-record; just continue.

For the increment:

1. Re-read `INC-0x.md`, `ARCH.md`, and the `R#` it serves. Check its dependencies are complete.
2. Implement exactly its scope. No drive-by changes outside scope.
3. Run its acceptance checks and record the actual output.
4. **If it can't be completed, or a question arises the plan doesn't answer: stop.** Do not improvise or widen scope. Write `REPLAN.md`: what failed, evidence, which phase to re-enter (plan, architecture, or research), which transitive-dependent increments are shelved, and options. Update `STATUS.md`, commit the docs only, push, and wait.
5. If complete: mark it done in `INC-INDEX.md` and `STATUS.md`, then commit everything with exactly this message: `Increment 0x: <one-line summary from INC-0x.md>`. Push.
6. Report what was done and the acceptance evidence, then **pause**. Don't start the next increment until told (the user may say "continue through INC-03" to batch).
