# Write

Take an article from idea to a draft ready for my site. Run only when the user asks
("write an article about …", "make a brief for …", "draft this").

Either I or an agent writes the draft. Both follow [[writing-voice]].

## Folder

```
writing/
├── ideas.md                 # backlog
└── articles/<slug>/
    ├── brief.md             # plan: angle, audience, outline, research links
    └── draft.md             # the article text
```

`<slug>` is lowercase with hyphens and becomes the URL on the site.

## Stages

Each `brief.md` has `status:` with one of: `idea → researching → drafting → review → published`.

### 1. Idea
- Add a line to `writing/ideas.md`.

### 2. Brief
- Create `writing/articles/<slug>/brief.md` with this frontmatter and sections:

```markdown
---
type: article
status: idea
lang: id            # id | en
author: me          # me | agent (who writes the draft)
created: YYYY-MM-DD
updated: YYYY-MM-DD
agent: <name>
published:          # path on the site after publishing
tags: []
---
# <Working title>

**One line:** what the reader gets from this article.

## Angle
Why I am writing it; my personal context (from me, never invented).

## Reader
Who it is for and what they already know.

## Outline
1. Opening (personal context)
2. …
3. Closing

## Research
- [[wiki page]] — what it supports
- [[raw/...]] — source

## Open questions
- …
```

- Update the idea line in `ideas.md` to link the brief.
- Show the brief to the user before writing it (the usual draft-first rule).

### 3. Research
- Set `status: researching`.
- Digest useful sources with [[digest]], so knowledge lands in `wiki/research/` and can be reused.
- Link those pages under `## Research` in the brief.

### 4. Draft
- Set `status: drafting`.
- Read [[writing-voice]] first. Write `draft.md` in the site's post format:

```markdown
---
title: <Title>
date: 'YYYY-MM-DD'
excerpt: <one sentence>
---

<article>
```

- If an agent writes it: never invent personal stories; use `[TODO: …]` markers for missing context
  and `[UNTESTED]` for code that was not run.

### 5. Review
- Set `status: review`. Check facts against `raw/` sources, check the voice, resolve every `[TODO]`.

### 6. Publish
- Done by the user, or by an agent only when asked.
- Copy `draft.md` to `~/Sites/site/content/posts/<slug>.md`. Images go in the site's `public/img/<slug>/`.
- **In `~/Sites/site`, never run `git` or `gh`** (that repo's rule). The user commits.
- Set `status: published` and `published: ~/Sites/site/content/posts/<slug>.md` in the brief.
- Delete `draft.md` from the vault after publishing; the site repo is the only copy of the final text.

## Every stage
- Update `updated:` in the brief.
- Append to `log.md`: `## [YYYY-MM-DD] write | <slug> → <status> | <agent>`
