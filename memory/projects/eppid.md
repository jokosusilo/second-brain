---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [client, laravel, legacy, anri]
---
# E-PPID ANRI

ANRI's E-PPID public information portal (PPID: the public information service), a client project.

- Path: `~/Herd/eppid`
- Remote: GitLab `robbyprawira/e-ppid2026`
- Stack: Laravel 5.8, PHP ^7.1.3, MySQL, Redis, Laravel Mix + jQuery + Sass + Tailwind. Packages include
  JWT auth, FCM, Telegram notifications and login widget, PHPWord, dompdf, fast-excel.
- History: 382 commits since 2019-10-10.
- Status (2026-11-26): branch `dev`, last commit 2026-09-03 (logo, font, footer fixes).
  Untracked: `composer.phar`, `mago.toml`.
- Redesign upgrade steps (from readme): back up `.env`, database and storage, then run
  `php artisan migrate`, `php artisan eppid:encrypt-indentitas`, `php artisan eppid:update-filename`.

## Related
[[anri]] (same client, same old stack)

**Why:** Old Laravel version; the redesign needs a data migration step in order.
**How to apply:** Use Laravel 5.8 and PHP 7.1 APIs only. Follow the redesign steps on deploy.
