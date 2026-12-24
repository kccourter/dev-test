---
name: plan
description: Planning phase for the current goal. Splits the solution into increments (INC-01..) with dependencies and replan shelving rules.
disable-model-invocation: true
argument-hint: [optional sizing or ordering preferences]
---

Run the planning phase for the goal in the current worktree. Guidance from the user: `$ARGUMENTS`.

1. Read the goal docs, especially the approved `ARCH.md`. Invoking this skill is the user's approval of architecture: record it in `STATUS.md` (last approval: architecture, with today's date) and `DECISIONS.md`. If `ARCH.md` doesn't exist, architecture hasn't run: say so and stop.
2. Break the solution into small increments, each independently committable and verifiable. Write one file per increment, `INC-01.md`, `INC-02.md`, …, each with:
   - one-line summary (this becomes the commit message: `Increment 0x: <summary>`)
   - `R#` served
   - scope: files/components touched, and what is explicitly out
   - depends on: increment IDs
   - acceptance checks: concrete commands or observations that prove it done
   - if blocked: what to shelve (transitive dependents) and which phase to re-enter
3. Add `INC-INDEX.md`: dependency graph (mermaid), which increments can run sequentially vs in parallel, and a table mapping every `R#` to increments. Every `R#` must be covered; flag any that aren't.
4. Run the `reviewer` subagent over the increments for gaps, hidden dependencies, and oversized increments; fix real issues.
5. Update `STATUS.md` and `DECISIONS.md`. Commit as `Plan: NN-SLUG` and push.
6. Summarize and **stop**. Do not implement until told.
