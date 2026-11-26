# Save

Save something worth keeping from a conversation. Run only when the user asks ("save this", "remember this").

## Steps

1. **Pick what to keep.** From the conversation, take only what is useful later: a decision, an insight, a fact about the user, a lesson, a good answer. Leave out small talk and steps that are already done.
2. **Pick where it goes:**

   | Kind | Destination |
   |---|---|
   | About the user: preferences, background, how they work | `memory/user/` |
   | Context or decision for a project | `memory/projects/<project>.md` |
   | What worked, what failed, feedback for agents | `memory/lessons/` |
   | Knowledge about a topic from research | `wiki/research/concepts/` or `entities/` |
   | What the user now understands about a topic they study | `wiki/learning/<topic>/` |
   | A raw idea that needs work later | `inbox/` |

3. **Search for an existing page.** Read `index.md` and search the destination folder. Prefer updating an existing page over creating a new one.
4. **Show the draft.** Show the path, whether it is new or an update, and the exact content. For an update, show only what changes.
5. **Write after the user confirms.** Use the page format in `AGENTS.md`. Set `agent:` to your name and `updated:` to today.
6. **Update `index.md`** if a page is new or its summary changed.
7. **Append to `log.md`:** `## [YYYY-MM-DD] save | <path> | <agent>`
8. **Report** the files written.

## Rules for memory

- One fact or decision group per file. Short.
- End with **Why:** and, when useful, **How to apply:**.
- Convert relative dates ("next week") to absolute dates.
- Do not save what the code, git history, or another page already records.
- Never save secrets.
