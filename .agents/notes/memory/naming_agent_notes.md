---
name: "Naming: agent-notes vs. claude-notes"
section: project
description: Tool-neutral; the data is for the team, not for one tool
created: 2026-04-26
updated: 2026-04-26
---

The directory is `.agents/notes/` (not `.claude/notes/`) and the spec
is named `agent-notes` (not `claude-notes`) because the data belongs
to the team and is read by any agent that follows the protocol. Tying
the name to one vendor would contradict the cross-tool goal.

`.agents/` mirrors `AGENTS.md` (the cross-tool standard). The hidden
form follows the convention used by Claude Code (`.claude/`), OpenCode
(`.opencode/`), Cursor (`.cursor/`), etc., for tool-related directories.

Humans still see `.agents/` in `git diff`, PR review, and `ls -la`.
AGENTS.md (which everyone reads) points to it for human discoverability.
