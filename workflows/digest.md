# Digest

Turn a source into wiki pages. Run only when the user asks.

## Input

One of:
- A file the user put in `inbox/` or `raw/`.
- A URL or pasted text.

## Steps

1. **Store the source.** If it is not in `raw/` yet, propose a path (`raw/articles/<name>.md`, `raw/papers/<name>.pdf`, images in `raw/assets/`). After the user confirms, save it there unchanged. If it came from `inbox/`, move it to `raw/`.
2. **Read it fully.** Do not summarize what you have not read.
3. **Discuss.** Tell the user the 3–5 key takeaways in a few lines. Ask what matters most to them. Their answer guides emphasis.
4. **Check what exists.** Read `index.md`. Find related pages in `wiki/research/` and `wiki/learning/`.
5. **Draft the changes** and show them to the user:
   - New `wiki/research/sources/<name>.md`: summary, key points, link to the raw file.
   - New or updated pages in `concepts/` and `entities/`.
   - Contradictions with existing pages: record both claims with sources.
   - If the source relates to a topic the user is learning, propose an update to `wiki/learning/<topic>/`.
6. **Write after confirmation.** Use the page format in `AGENTS.md`.
7. **Update `index.md`** with every new page.
8. **Append to `log.md`:** `## [YYYY-MM-DD] digest | <source title> | <agent>`
9. **Report** the list of files created and changed.

## Notes

- One source at a time, with the user involved.
- One source often touches several pages. That is expected.
