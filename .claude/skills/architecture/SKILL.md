---
name: architecture
description: Architecture phase for the current goal. Builds ARCH.md - affected components, new components, blast radius, patterns.
disable-model-invocation: true
argument-hint: [optional constraints or chosen approach]
---

Run the architecture phase for the goal in the current worktree. Guidance from the user: `$ARGUMENTS`.

1. Read the goal docs, especially the approved `RESEARCH.md` and its chosen approach. Invoking this skill is the user's approval of research: record it in `STATUS.md` (last approval: research, with today's date) and `DECISIONS.md`, including any approach the user chose. If `RESEARCH.md` doesn't exist, research hasn't run: say so and stop.
2. Inspect the actual codebase. Identify: existing components affected, new components needed, interfaces and data flow, how to minimize blast radius (seams, adapters, feature flags, additive changes first), and the patterns to follow, matching what the repo already does.
3. Write `ARCH.md`: component map (a mermaid diagram is welcome), per-component change list tied to `R#`, new-component sketch, blast-radius assessment, testing strategy, rollback story, risks, and open questions.
4. Run the `reviewer` subagent on `ARCH.md` against `PLAN-00.md` and fix real gaps it finds.
5. Update `STATUS.md` and `DECISIONS.md`. Commit as `Architecture: NN-SLUG` and push.
6. Summarize and **stop**. Do not start planning until told.
