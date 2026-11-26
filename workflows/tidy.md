# Tidy

Health check for the vault. Run only when the user asks.

## Steps

1. **Scan** `wiki/`, `memory/`, `index.md`, and `log.md`.
2. **Find problems:**
   - Duplicate or overlapping pages and memories.
   - Contradictions between pages.
   - Stale claims that a newer source has replaced.
   - Outdated memories (old decisions, finished projects).
   - Orphan pages (no other page links to them).
   - Broken links, and links to pages that should exist but do not.
   - Pages missing from `index.md`, or index entries for pages that no longer exist.
   - Pages without frontmatter or with a wrong format.
   - Files left in `inbox/` for a long time.
3. **Report** the problems as a list, grouped by type, with a proposed fix for each.
4. **Fix only what the user approves.** Never delete without explicit approval.
5. **Update `index.md`** to match the result.
6. **Append to `log.md`:** `## [YYYY-MM-DD] tidy | <short summary> | <agent>`
7. **Suggest next steps:** open questions, gaps worth researching, sources to digest.
