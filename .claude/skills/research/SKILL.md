---
name: research
description: Research phase for the current goal. Builds RESEARCH.md - options, prior art, risks, recommendation.
disable-model-invocation: true
argument-hint: [optional focus or questions]
---

Run the research phase for the goal in the current worktree (`docs/NN-SLUG`). Extra focus from the user: `$ARGUMENTS`.

1. Read `README.md`, `PLAN-00.md`, `STATUS.md`, `DECISIONS.md` for the goal. Invoking this skill is the user's approval of bootstrap: record it in `STATUS.md` (last approval: bootstrap, with today's date) and `DECISIONS.md`. If `PLAN-00.md` doesn't exist, bootstrap hasn't run: say so and stop.
2. Investigate how the problem is solved: existing code in this repo, popular approaches, libraries, standards, prior art. For broad sweeps use the `researcher` subagent so raw material stays out of the main context. Cite sources (URLs, file paths).
3. Write `RESEARCH.md`: problem framing, 2–4 candidate approaches with trade-offs, what each means for each `R#`, risks and unknowns, a recommendation, and questions for the user.
4. Update `STATUS.md` (phase: research, awaiting review) and add to `DECISIONS.md`. Commit as `Research: NN-SLUG` and push.
5. Summarize findings briefly, then **stop**. Iterate on `RESEARCH.md` as the user redirects. Do not start architecture until told.
