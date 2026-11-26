---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [api-kit, go]
---
# gk

Go API starter kit modelled on Laravel Sanctum. One static binary for API + CLI.

- Path: `~/Code/gk` (earlier folders `go-kit` and `gak` no longer exist)
- Stack: Go 1.27, chi, database/sql + sqlc, goose, validator, slog, cobra. MySQL 8 / MariaDB 10.11+.
- Status (2026-11-15): 14 commits, through phase 7 (developer experience).
- Design: Go best practices, not Laravel magic. No service container, no facades, no globals;
  constructor injection. Auth: opaque `<id>|<secret>` tokens and sessions, no JWT.
- Source of truth: repo `AGENTS.md`, `docs/ROADMAP.md`, `docs/STRUCTURE.md`.

## Related
[[hono-kit]] · [[api-auth-kits/overview]]

**Why:** Goravel already copies Laravel in Go; gk is different on purpose.
**How to apply:** Never propose containers, facades, or global state. Keep packages small.
