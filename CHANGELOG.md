# Changelog

All notable changes to the agent-notes specification follow semver.

## v1.0 — 2026-04-26

Initial release.

- Two artifact types: memory notes (committed, INDEX-cataloged) and
  session notes (committed, never auto-loaded).
- Tiered INDEX format: full descriptions up to 50 entries, slug-only up
  to 200, sectioned beyond 200. Tier transitions performed
  automatically by the agent during reconciliation.
- Memory loads on demand: only INDEX read at session start; full bodies
  read when an entry is relevant.
- Session notes loaded only on demand via pattern search.
- Agent-driven installer (`INSTALL.md`) — no CLI, no plugin, no
  per-runtime dependency.
- Cross-tool: works with Claude Code (via `@AGENTS.md` import),
  OpenCode (native), and any other agent that reads `AGENTS.md`.
- Cross-platform filename format (`YYYY-MM-DDTHH-MM-SSZ_slug.md` —
  Windows-safe).
- Human direct edits to any notes file are first-class; the agent
  reconciles INDEX automatically next session.
