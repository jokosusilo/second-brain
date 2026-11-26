---
type: learning
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [api, auth, comparison]
---
# API auth kits: one design, four stacks

Same Sanctum-style API built in Hono, Hono on Workers, Fastify, and Go.

## Shared design
- Bearer tokens (mobile, servers) + cookie sessions with CSRF (SPA).
- Register, email verification, password reset, rate limits, policies.
- Soft deletes, pagination, `PATCH` with optional fields, UUIDv7 ids made in the app.
- Errors `{ message, code, errors? }`; success `{ data }` / `{ data, meta }`; snake_case JSON.
- A `kit` CLI: migrate, seed, prune, make:module.

## Comparison
| | hono-kit | hw | fk | gk |
|---|---|---|---|---|
| Runtime | Node 24 | Cloudflare Workers | Node 24 | Go 1.27 binary |
| Database | MySQL | D1 (SQLite) | MySQL | MySQL / MariaDB |
| Query layer | Drizzle | Drizzle | Drizzle | sqlc |
| Validation | Zod | Zod | TypeBox (Ajv) | validator |
| API docs | Scalar | Swagger UI | Swagger | — |
| CLI | citty | citty | citty | cobra |
| Structure | modules + services | modules + services | Fastify plugins + repositories | packages per module |

## What I learned
- (to fill in by me)

## Open questions
- (to fill in by me)

## Related
[[hono-kit]] · [[hw]] · [[fk]] · [[gk]] · [[next-kit]]
