---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [personal, nextjs, blog, portfolio]
---
# site (portfolio and blog)

My portfolio and Markdown blog at https://jokosusilo.web.id.

- Path: `~/Sites/site`
- Remote: GitHub `jokosusilo/site`
- Stack: Next.js 16 App Router, React 19, TypeScript 7, Tailwind CSS v4 (CSS-first, no config file),
  markdown-it + Shiki, yaml, date-fns. No database. Node 24.22.3, pnpm 11.23.0, oxlint + oxfmt,
  Node test runner with `tsx`.
- Pages: `/`, `/articles`, `/uses`, `/about`, `/bookmark`, `/[slug]` articles, `/api/og` preview images.
- Content: 15 Markdown posts in `content/posts/` (file name = slug); other content is JSON in `content/`.
- Design: "Nano Titanium" layout; `design.pen` (pen.dev, open only with the pencil MCP tools);
  `PRODUCT.md`, `DESIGN.md`.
- Status (2026-11-26): branch `main`, clean. Redesign merged 2026-11-24 (PR #44); App Router
  migration 2026-11-03 (PR #41). Started 2020-06-24.

## Rules from the repo
- **No `git` or `gh` commands at all, not even read-only ones.** Stricter than the global rules.
- Make only the requested changes. Do not deploy or touch production.
- `/api/og` must stay on the Node.js runtime.
- New page prototypes go in `app/prototypes/<page>/`, then move into `app/`.

## Related
[[how-i-work]]

**Why:** Personal site with its own strict git rule.
**How to apply:** Read the repo `AGENTS.md` for verification commands. Never run git there.
