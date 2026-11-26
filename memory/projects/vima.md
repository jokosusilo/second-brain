---
type: memory
category: project
created: 2026-11-26
updated: 2026-11-26
agent: claude-code
tags: [swift, video, cli]
---
# vima

Swift CLI that turns a Swift DSL into MP4 explainer videos on macOS, built for AI agents to drive.

- Path: `~/Code/vima` (do not move: channels depend on it by path, or set `VIMA_SOURCE`)
- Stack: Swift 5.10 SwiftPM, CoreGraphics, AVFoundation; macOS voices (en-US, id-ID),
  optional Gemini / ElevenLabs TTS.
- Status (2026-11-11): 22 commits, plans 001–007 completed.
- Rule: a public API change updates `Templates/project/AGENTS.md`, `channels/demo/AGENTS.md`,
  `docs/how-to-use.md`, and `scripts/public-names.txt` together.

## Related
[[how-i-work]]

**Why:** Agents write the videos, so the agent docs must match the API.
**How to apply:** Check that rule before finishing any public API change.
