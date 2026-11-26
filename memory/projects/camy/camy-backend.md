---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [work, camy, laravel, livewire]
---
# Camy backend

Laravel backend: versioned JSON APIs (`/api`, `/api/v3`, `/api/v4`) for the frontend, plus a Livewire admin.

- Repo: GitLab `hrcentro/camy-backend-v2`
- Shared stack: MySQL, Redis, Alpine, Tailwind 3.4, Vite, spatie/laravel-permission, S3, Resend,
  Browsershot/Puppeteer certificates, Midtrans, Excel exports.
- Structure: controllers per API version (`Api`, `V3`, `V4`), repositories per domain bound in
  `AppServiceProvider`, Livewire admin in `app/Http/Livewire/`. `docs/` is gitignored.

## Checkouts (state on 2026-11-26)

| Folder | Branch | Stack | Last commit | Local changes |
|---|---|---|---|---|
| `~/Herd/camy-v3` | `main` | Laravel 9, Livewire 2, PHP ^8.0.2, Passport | 2026-10-29 (pretest session) | 12 untracked (agent files, docs, `Certificate2` action, `routes/web2.php`, a `_bak` view) |
| `~/Herd/camy` | `camy-v4` | Laravel 12, Livewire 4, PHP ^8.3, Passport + Sanctum | 2026-11-20 (superadmin improvement) | Clean |
| `~/Herd/camy-v4` | `feat/use-sanctum` | **Laravel 13**, Livewire 4, PHP ^8.3, **Sanctum only** | 2026-11-02 (Laravel 13 upgrade) | 5 (`.gitignore`, agent/tool files) |

### `main` (camy-v3): production
- Plans 01–05: sidebar icons, breadcrumbs, email campaign attachments, training index search, queue hardening.
- Its latest commit is already contained in `camy-v4`.

### `camy-v4` (camy): v4 integration
- 70 commits ahead of `main`. Laravel 12 + Livewire 4 upgrade.
- Recent: superadmin wallet, superadmin improvements, logbook fix, certificate fix, k8s deploy config.
- Plan: AWS → Alibaba OSS + DirectMail migration (2026-10-20).

### `feat/use-sanctum` (camy-v4): Sanctum + Laravel 13
- Plan 008: replace Passport with Sanctum SPA cookie auth. Plan 009: upgrade to Laravel 13.
- Also: mobile endpoint, default error page, package upgrades.
- Pushed. **Not merged into `camy-v4`:** 6 commits ahead, 35 behind.
- Docs: `docs/architecture.md`, `docs/roadmap.md`, `docs/sanctum-spa-auth.md`.
- Pairs with the frontend `feat/use-sanctum` in `~/Sites/camy-fe-v4`.

## Related
[[camy]] (hub) · [[camy-frontend]] · [[camy-chatbot]]

**Why:** Three checkouts of one repo on different Laravel versions.
**How to apply:** Use the Laravel and Livewire version of the checkout you are in. Auth changes on
`feat/use-sanctum` need the matching frontend change.
