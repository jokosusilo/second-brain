---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [personal, macos, config, dotfiles]
---
# dotfiles

My macOS config: zsh, git, Starship, Ghostty, Alacritty, VS Code theme, Herdr app, Claude Code.

- Path: `~/dotfiles`
- Remote: GitHub `jokosusilo/dotfiles`
- Install: `./install.sh` makes symlinks (`ln -sf`, replaces files at the targets). At the end it runs
  `~/.agents/install.sh` for the agent rules and skills ([[ai-agents]]).
- Status (2026-11-26): branch `master`, 15 commits since 2020-06-14, last 2026-11-22.
  Uncommitted: `claude/settings.json`, `git/.gitignore_global`, `shell/.zshrc` changed;
  `claude/settings.json.bak` and `ghostex/` untracked.

## What links where
| In repo | Linked to |
|---|---|
| `shell/.zshrc`, `.zsh_exports`, `.zsh_aliases`, `.functions` | `~/` |
| `git/.gitconfig`, `git/.gitignore_global` | `~/` |
| `.config/starship.toml` | `~/.config/starship.toml` |
| `.config/ghostty/` | `~/.config/ghostty` |
| `vscode/<theme>/` | `~/.vscode/extensions/` |
| `.config/herdr-app/` personal files (settings, keys, 2 layouts, every mod) | `~/.config/herdr-app/` |
| `claude/settings.json`, `statusline-starship.sh`, `keybindings.json` | `~/.claude/` |
| `.config/alacritty/` | not linked by the script (link by hand) |

Not linked: `vscode/settings.json` and `vscode/mcp.json` are copies (VS Code Settings Sync is still on).
`macos-app.md` lists apps to install by hand.

## Gotchas
- **Links get replaced by real files.** Claude Code, Orca, ghostex, or Herdr's Settings can overwrite a
  linked `settings.json` with a regular file. Check with `ls -l`; copy the file back into the repo and run
  `./install.sh` again.
- Ghostty: a config in `~/Library/Application Support/com.mitchellh.ghostty/` overrides this repo. Keep none there.
- Claude Code config folder is `claude/`, not `.claude/`, so Claude Code does not treat it as project settings.
- `claude/settings.json`: the status line runs through the ghostex wrapper; hooks come from Orca. Tokens come
  from env vars at runtime. **Never put secrets in this file.**
- Herdr: `better-*` mods are patched to use VS Code **Modern** icons (I prefer them). A manual mod update
  removes the patch; the steps to re-apply it are in `readme.md` → "Herdr app" → "Customizations"
  (since 2026-11-22). Edits to linked mods may need a layout switch (`ctrl-shift-l`) or a Herdr restart.
- VS Code settings expect the CommitMono font, `mago` in `~/.local/bin`, and `oxfmt`/`oxlint` in `~/Library/pnpm/bin`.

## Related
[[ai-agents]] · [[how-i-work]]

**Why:** Most of my tools read their config through these links; a broken link silently drops my settings.
**How to apply:** Edit config in `~/dotfiles`, not at the target. Read `readme.md` before changing Herdr mods
or Claude Code settings. Never copy secrets into the repo.
