---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [api-kit, typescript, fastify]
---
# fk

Fastify version of hono-kit, same HTTP API.

- Path: `~/Code/fk`
- Stack: Fastify 5, TypeBox, Drizzle (MySQL), `@fastify/*` plugins (auth, cookie, rate-limit, swagger), citty CLI.
- Status (2026-11-18): 12 commits; plans 001–010 (latest: CLI `make:module`, `db:prune`, `route:list`).
- Source of truth: repo `AGENTS.md`, `docs/ROADMAP.md`, `docs/plans/`.

## Related
[[hono-kit]] · [[api-auth-kits/overview]]

**Why:** Keeps the same contract as hono-kit in Fastify's plugin style.
**How to apply:** Follow the Fastify plugin conventions in its AGENTS.md, not Hono's.
