# Second Brain — Agent Rules

This vault is a shared, agent-agnostic knowledge base for **research**, **learning**, and **shared agent memory**.
Any agent (Claude Code, Codex, OpenCode, Pi, Cursor, …) follows these rules. They are plain markdown so no tool is required.

The idea comes from Karpathy's "LLM Wiki" pattern: knowledge is written once into linked pages and kept current, instead of being re-derived from sources every time.

## Core rules

1. **Read freely, write only on request.** Agents may read anything in this vault at any time. Agents write only when the user asks (for example "save this", "digest this", "tidy up").
2. **Draft first, then confirm.** Before writing, show the user what you will create or change (file paths and content). Write only after the user confirms.
3. **Never commit.** Do not run `git commit`, `push`, or any command that changes git history. The user reviews with `git diff` and commits.
4. **Never edit `raw/` or `notes/`.** `raw/` holds original sources. `notes/` holds the user's own writing.
5. **No secrets.** Never save passwords, API keys, tokens, or private data of other people.
6. **Update before you add.** Search for an existing page first. Update it instead of creating a duplicate.
7. **Always update `index.md` and `log.md`** when you add, change, or delete a page.
8. **Write in English**, for a human reader: short pages, a one-line summary at the top, clear headings.

## Layout

| Path | Contents | Agents write? |
|---|---|---|
| `AGENTS.md` | These rules | Only when the user asks |
| `CLAUDE.md` | Imports `AGENTS.md` for Claude Code | No |
| `index.md` | Catalog of every page with a one-line summary | Yes, with every change |
| `log.md` | Append-only record of every change | Yes, append only |
| `workflows/` | Step-by-step procedures | Only when the user asks |
| `inbox/` | Quick drops, not processed yet | On request |
| `raw/` | Original sources (`articles/`, `papers/`, `assets/`) | **Never edit.** Add a new file only when the user asks |
| `wiki/research/sources/` | One summary page per raw source | On request |
| `wiki/research/concepts/` | Ideas, techniques, patterns | On request |
| `wiki/research/entities/` | People, tools, organizations | On request |
| `wiki/learning/<topic>/` | What the user understands about a topic | On request |
| `memory/user/` | Who the user is, preferences, how they work | On request |
| `memory/projects/` | Context and decisions per project | On request |
| `memory/lessons/` | What worked, what didn't, feedback | On request |
| `writing/ideas.md` | Backlog of article ideas for the user's site | On request |
| `writing/articles/<slug>/` | `brief.md` (plan) and `draft.md` (text) per article in progress | On request |
| `notes/` | The user's own notes and journal | **Never** |

## Workflows

Follow the matching file in `workflows/` step by step.

| User says | Workflow |
|---|---|
| "digest this", "add this source" | [[workflows/digest]] |
| "ask the brain", "what do we know about…" | [[workflows/ask]] |
| "save this", "remember this" | [[workflows/save]] |
| "tidy up", "health check" | [[workflows/tidy]] |
| "write an article", "make a brief", "draft this" | [[workflows/write]] |

## Content types

- `wiki/` holds knowledge: what is true, with sources.
- `memory/` holds context: about the user and their projects.
- `writing/` holds output: what the user wants to say, in their voice. Before writing for the user,
  read [[writing-voice]]. Never invent personal stories or experiences.

## Page format

Every page in `wiki/` and `memory/` starts with frontmatter:

```yaml
---
type: source | concept | entity | learning | memory | article
category: user | project | lesson   # memory pages only
created: YYYY-MM-DD
updated: YYYY-MM-DD
agent: claude-code | codex | opencode | ...   # who last wrote it
sources: [[raw/...]]                 # wiki pages: where claims come from
tags: []
---
```

Then:

1. `# Title`
2. One-line summary.
3. Body with headings.
4. `## Related` with `[[links]]` to other pages.

Memory pages also end with **Why:** (why it matters) and, when useful, **How to apply:**.

## Naming

- File names: lowercase, words joined with hyphens: `llm-wiki-pattern.md`.
- Projects are organized by product, not by disk location. A product with one repo gets one file
  `memory/projects/<product>.md`. A product with more than one repo gets a folder
  `memory/projects/<product>/` with a hub page `<product>.md` (product summary, a folder map of
  every local path → repo → branch → role, product-level open work) and one page per repo named
  `<product>-<role>.md` (for example `camy-backend.md`).
- File names stay unique across the vault, so `[[name]]` links work without a folder path.
- One topic per page. One fact or decision group per memory file.
- Link with `[[file-name]]` (Obsidian style). Links to pages that do not exist yet are allowed. They mark gaps.

## Truth and sources

- `raw/` is the ground truth. The wiki is a map of it.
- For exact facts (numbers, quotes, dates), check the raw source, not only the wiki summary.
- When sources disagree, record both claims with their sources. Do not pick one silently.
- Mark uncertain claims as `(unverified)`.

## log.md format

Append one line per operation:

```
## [YYYY-MM-DD] <operation> | <title or path> | <agent>
```

Operations: `digest`, `ask`, `save`, `tidy`, `write`, `delete`.
To see recent activity: `grep "^## \[" log.md | tail -10`.
