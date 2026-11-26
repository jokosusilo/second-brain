---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [api-kit, typescript, hono, cloudflare]
---
# hw

hono-kit for Cloudflare Workers + D1 only (ADR 0002).

- Path: `~/Code/hw`
- Stack: Hono 4, Zod OpenAPI, Drizzle (sqlite-core) on D1, wrangler, daily Cron Trigger prune.
- Status (2026-11-22): 7 commits; latest: Workers logs, limits.
- D1 limits: max 100 bound parameters per query; timestamps are integer ms.
- Source of truth: repo `AGENTS.md`, `docs/ROADMAP.md`.

## Related
[[hono-kit]] · [[api-auth-kits/overview]]

**Why:** Same API as hono-kit, different runtime; differences live in D1 and Workers.
**How to apply:** Compare against hono-kit before porting a change.
