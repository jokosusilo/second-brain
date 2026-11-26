---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [personal, ai, agents, skills]
---
# ~/.agents (shared agent rules and skills)

One copy of my global agent rules and skills, linked into every agent's config folder.

- Path: `~/.agents`
- Remote: GitHub `jokosusilo/ai`
- Status (2026-11-26): branch `main`, 4 commits (2026-11-22). Untracked: `.skill-lock.json`.

## How it is linked
`install.sh` (run directly or from `~/dotfiles/install.sh`) makes symlinks:

| Source | Target |
|---|---|
| `AGENTS.md` | `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` (Codex only when `~/.codex` exists) |
| `skills/<name>/` | `~/.claude/skills/<name>` and `~/.codex/skills/<name>` |

- Default skills: `init-context spec plan build review`. Others: `./install.sh <name>` or `--all`.
- `./install.sh -n` shows changes without making them. It never replaces real files, only links.

**So editing `~/.agents/AGENTS.md` changes the global rules of Claude Code and Codex at once.**

## Global rules (`AGENTS.md`)
A project's own `AGENTS.md` overrides them. In short: read the project's `AGENTS.md` first; no git writes
unless asked, never discard work; no new dependencies or secrets; verification order (project
Verification section → task runner → say there are no tests); concise ASD-STE100-style writing;
use CodeGraph when a repo has `.codegraph/`.

## Skills: the development workflow
Skills pass work through numbered files in the project's `docs/plans/`.

| Skill | Writes | Job |
|---|---|---|
| `/init-context` | root `AGENTS.md` | Discover stack, conventions, verification. Once per repo |
| `/spec` | `NNN-<slug>-spec.md` | What and why for large or unclear work. No code |
| `/plan` | `NNN-<slug>.md` | Step-by-step plan a cheaper model can follow. No code |
| `/build` | code + plan progress | Execute a plan, make a small change, or fix review findings. No design decisions |
| `/review` | `NNN-<slug>-review.md` | Read-only review: bugs, missed requirements, security |
| `/build-then-review` | — | **Draft.** Builder agent in a new Herdr pane, then review here. Only `sonnet` builder verified |

Flow by size: small → `/build` → `/review`; medium → `/plan` → `/build` → `/review`;
large → `/spec` → `/plan` → `/build` → `/review`. Use a cheaper model to build and a stronger one to review.

Other skill: `isometric-illustrations` (animated isometric SVGs, needs Python 3).

## Related
[[dotfiles]] · [[how-i-work]]

**Why:** This repo is the source of every agent's global behavior and of my spec → plan → build → review workflow.
**How to apply:** Change global agent rules here, not in `~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md`
(they are links). A new skill goes in `skills/<name>/SKILL.md`; shared rules stay in `AGENTS.md`.
