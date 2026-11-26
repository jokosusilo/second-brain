---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [work, camy, nextjs]
---
# Camy frontend

Next.js frontend: training catalog, learning sessions and quizzes, articles, dashboards, organization subdomain pages.

- Repo: GitLab `hrcentro/camy-fe-v2` (package name `camy-fe-v2`)
- Talks to the [[camy-backend]] API (legacy, `v3/`, and `v4/` endpoints side by side).
- Integrations: Google OAuth, Google Analytics, Facebook Pixel, LogRocket, S3 upload signing.
- Deploy: Docker (Next standalone output) + PM2.

## Checkouts (state on 2026-11-26)

| Folder | Branch | Stack | Last commit | Local changes |
|---|---|---|---|---|
| `~/Sites/camy-fe-v3` | `main` | Next 14, React 18 | 2026-11-14 (config) | 8 (npm → pnpm files, docs, `public/mentor copy/`) |
| `~/Sites/camy-fe-v4` | `feat/use-sanctum` | **Next 16.4, React 19.3**, TS 5.9, Zustand, oxlint/oxfmt | 2026-11-01 | 7 (agent/tool files, `.env.production.bak`) |
| `~/Sites/camy-chatbot` | `feature/dev-chatbot` | Next 14, React 18 | 2026-05-16 | 3 (incl. `src/services/chatbot.service.ts`) |

⚠️ `~/Sites/camy-chatbot` is **this frontend repo**, not the Python service at `~/Herd/camy-chatbot`.

### `main` (camy-fe-v3): production
- Docs: specs 001–003 (template manager loading, wallet API deduplication), audits (auth, quiz, API endpoints).

### Remote `camy-v4`: v4 integration (no local checkout)
- 107 commits ahead of `main`. Latest merge 2026-11-24 (password security on registration).

### `feat/use-sanctum` (camy-fe-v4): Sanctum + Next 16
- Plans 001–005: API modernization, Next 15, Next 16, oxlint/oxfmt, Sanctum SPA auth review.
- Auth: httpOnly Sanctum session cookie + `XSRF-TOKEN`. Call the API only through `apiClient`,
  a service, or `REST.ts`, never `fetch`. Call `ensureCsrfCookie()` before login/register.
- **Not merged into `camy-v4`:** 5 commits ahead, 48 behind. Pushed.
- Rules in `docs/roadmap.md`: keep Tailwind on v3; one change per task slice.
- Roadmap next tasks (2026-10-23): run migration smoke checks, stop sending `auth-token` as a
  response header in `src/proxy.ts`, move the Google OAuth client secret out of `next.config.js`
  and rotate it, fix 15 lint errors, add merge-request CI.
- Baseline (2026-10-23): 157 type errors, 15 lint errors, no automated tests.

### `feature/dev-chatbot` (camy-chatbot folder)
- Connects the chatbot page to [[camy-chatbot]]. Not merged into `dev`.

## Related
[[camy]] (hub) · [[camy-backend]] · [[camy-chatbot]]

**Why:** Three checkouts on very different Next.js and React versions.
**How to apply:** Check which checkout you are in before using Next.js APIs. Read `AGENTS.md` and
`docs/architecture.md` in `camy-fe-v4` before touching auth, routing or API access.
