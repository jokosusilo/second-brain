---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [client, laravel, legacy, anri]
---
# ANRI website

Official website of Arsip Nasional Republik Indonesia (ANRI), a client project.

- Path: `~/Herd/anri`
- Remote: GitLab `robbyprawira/anri2026`
- Stack: Laravel 6, PHP ^7.2, MySQL, Redis, Laravel Mix + jQuery + Tailwind. Packages include
  laravel-widgets, seotools, dompdf, model caching, Google Analytics Data API, recaptcha v3, captcha, Excel.
- History: 778 commits since 2019-09-10.
- Status (2026-11-26): branch `master`, last commit 2026-09-16 ("naskah sumber info").
  Recent work: redesign fixes (UI builder, pagination, archive editing), captcha turned on.
  Untracked: `composer.phar`, `mago.toml`.
- Branches: `dev`, `feat/redesign`, and several `fix/*` (homepage, revision, UI, reset password).

## Related
[[eppid]] (same client, same old stack)

**Why:** Long-running client site on an old Laravel and PHP version.
**How to apply:** Use Laravel 6 and PHP 7.2 APIs only. Do not suggest upgrades unless asked.
