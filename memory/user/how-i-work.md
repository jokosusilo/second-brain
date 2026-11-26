---
type: memory
category: user
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [workflow, preferences]
---
# How I work

Spec → phased plans → review per phase, with AGENTS.md in every repo.

## Workflow
- Every repo has a root `AGENTS.md` (stack, key paths, conventions, verification). `CLAUDE.md` imports it.
- Big work: spec, then phased plans, then a review per phase, in `docs/plans/NNN-<topic>-*.md`.
- Decisions in `docs/ROADMAP.md`; some repos also use `docs/adr/`.
- I commit myself. Agents leave changes uncommitted.
- No new dependencies without asking.

## Tool defaults
- JS/TS: pnpm (not npm), Node 24, TypeScript strict ESM, oxlint + oxfmt.
- Docs: short, active, ASD-STE100-style sentences.

## Style of working
- I try a change, then often revert it. Keep changes small and easy to undo; confirm a look before going further.
- I learn by comparison: I like Laravel comparisons when choosing options in other stacks.
- I build the same design in several stacks to compare them.

## Related
[[ai-agents]] (skills behind this workflow) · [[dotfiles]] · [[api-auth-kits/overview]] · [[hono-kit]] · [[gk]] · [[next-kit]]

**Why:** Shared context so every agent works the way I expect, in any repo.
**How to apply:** Follow these defaults unless the repo's AGENTS.md says otherwise.
