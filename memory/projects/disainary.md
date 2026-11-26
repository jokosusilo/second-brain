---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [nextjs, supabase, education, dictionary]
---
# Disainary (Digital Science Dictionary)

Bilingual (Indonesian ↔ English) science dictionary for students and science teachers. Disainary is short for "Kamus Digital Sains" (digital science dictionary).

- Path: `~/Sites/disainary.com`
- Remote: GitHub `jokosusilo/science-dictionary`
- Background: built under the DPPM Kemenristekdikti 2025 research grant, by researchers from
  STKIP Modern Ngawi and Universitas Trunojoyo Madura.
- Stack: Next.js 15.4, React 19, Tailwind v4, Radix UI (shadcn style), react-hook-form + Zod,
  TanStack Table, Recharts, Supabase (`@supabase/ssr`).
- Features: two-way term translation, definitions, word class, examples, pronunciation audio,
  word library (`/words`), search analytics, admin dashboard (`/dashboard`).
- Status (2026-11-26): 48 commits since 2025-07-05. Branch `feat/improve-ui`, 7 commits ahead of
  `main`, last commit 2026-09-05 (dashboard and homepage). Untracked: `PRODUCT.md`, `.impeccable/`,
  `pnpm-workspace.yaml`. A remote Vercel branch for a React Server Components CVE fix exists.

## Rules
- Keep the grant credits, institutional logos, and author attribution (listed in `PRODUCT.md`
  and `src/app/about/page.tsx`). They are required.
- Scientific correctness first; tone is scholarly but accessible.

## Related
[[how-i-work]]

**Why:** Research-grant product with required credits.
**How to apply:** Never remove or change credits or logos without asking.
