---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [work, camy, hub]
---
# Camy (Collaboration Academy)

Hub page. Training platform for CAMY.ID: trainings, workshops, participants, mentors, organizations, certificates, payments.

- Owner: work project, GitLab group `hrcentro`.
- Parts: Laravel backend + admin, Next.js frontend, Python RAG chatbot.
- Domain: trainings and workshops, participants, mentors, partner organizations (subdomain pages),
  check-in, pre/post tests and quizzes, certificates, vouchers, wallet, Midtrans payments, articles.

## Folder map (state on 2026-11-26)

Two repos have three local checkouts each, on branches that are **not merged** into one another yet.

| Folder | Repo | Branch | Role |
|---|---|---|---|
| `~/Herd/camy-v3` | backend | `main` | Production backend (Laravel 9) |
| `~/Herd/camy` | backend | `camy-v4` | v4 backend integration (Laravel 12) |
| `~/Herd/camy-v4` | backend | `feat/use-sanctum` | Sanctum + Laravel 13 |
| `~/Sites/camy-fe-v3` | frontend | `main` | Production frontend (Next 14) |
| `~/Sites/camy-fe-v4` | frontend | `feat/use-sanctum` | Sanctum + Next 16 |
| `~/Sites/camy-chatbot` | frontend | `feature/dev-chatbot` | Chatbot page. **Frontend, not the chatbot service** |
| `~/Herd/camy-chatbot` | chatbot | `main` | Python RAG service |
| `~/Herd/untitled folder/` | — | — | Old `camy-v3` copy + 348 MB zip (2026-08-08), probably a backup |

Repos: backend `hrcentro/camy-backend-v2`, frontend `hrcentro/camy-fe-v2`, chatbot `hrcentro/camy-chatbot`.

## How the parts pair
- Production: `~/Herd/camy-v3` ↔ `~/Sites/camy-fe-v3` (both `main`).
- v4 integration: `~/Herd/camy` (`camy-v4`) ↔ remote frontend `camy-v4` (no local checkout on that branch).
- Sanctum auth: `~/Herd/camy-v4` ↔ `~/Sites/camy-fe-v4` (both `feat/use-sanctum`). Must ship together.
- Chatbot: `~/Herd/camy-chatbot` (service) ↔ `~/Sites/camy-chatbot` (frontend page).

## Open work (product level)
- Bring both `feat/use-sanctum` branches up to date with `camy-v4`, then merge them together
  (backend 35 commits behind, frontend 48 behind).
- Merge `camy-v4` into `main` on both repos when v4 is ready.
- Merge or drop the old frontend `feature/dev-chatbot` branch (last commit 2026-05-16).

## Shared rules
- UI restyle scope in the backend admin: Livewire only. Skip mail and notification views (decided 2026-11-18).
- Workflow: spec → plan → build → review, plans in each repo's `docs/plans/`.

## Pages
- [[camy-backend]] — Laravel API + Livewire admin
- [[camy-frontend]] — Next.js frontend
- [[camy-chatbot]] — Python RAG chatbot + recommendations
- [[how-i-work]]

**Why:** Two repos with three checkouts each, split across `~/Herd` and `~/Sites`, are easy to confuse.
**How to apply:** Find your current folder in the folder map first. Confirm the folder and branch with
the user before working. This page is a snapshot; check git for the current state.
