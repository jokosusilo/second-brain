---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [api-kit, typescript, hono]
---
# hono-kit

Hono API starter kit modelled on Laravel Sanctum. Node.js + MySQL. Reference version of the API kits.

- Path: `~/Code/hono-kit`
- Stack: Hono 4, `@hono/zod-openapi` + Zod 4, Drizzle (MySQL), Scalar docs, citty CLI, Vitest, tsup.
- Status (2026-11-25): 28 commits; latest work: login throttle, session lifetime, logs module, plan 11.
- Notes: token abilities are not used (every token has `["*"]`). Node only since plan 009.
- Source of truth: repo `AGENTS.md`, `docs/ROADMAP.md`, `docs/plans/`.

## Related
[[api-auth-kits/overview]] · [[hw]] · [[fk]] · [[gk]]

**Why:** Other kits copy its HTTP contract and DB schema.
**How to apply:** When the API contract changes here, check whether hw, fk, and gk need the same change.
