# Changelog

All notable changes to the agent-notes specification follow semver.

## v1.1 — 2026-04-26

Backward-compatible additions inspired by patterns from
[claude-mem](https://github.com/thedotmack/claude-mem), adapted as
prose for the "just prompts" approach (no new tools, no new runtime).

- **Three-layer search pattern for sessions.** The agent searches
  session notes in three passes (filename glance → frontmatter scan →
  full read), echoing claude-mem's progressive-disclosure search
  workflow but expressed entirely as instructions.
- **Synonym fallback.** If a literal search returns zero matches and
  the topic is likely covered, the agent retries with 2–3 variant
  phrasings before giving up. Pure-prompt approximation of semantic
  search.
- **Concrete capture triggers.** Replaces the v1.0 vague "non-trivial"
  judgment with explicit triggers for both memory notes (user hard
  rules, conventions discovered in code, repeated explanations,
  lifted from teammate sessions) and session notes (rejected
  approaches, multi-turn debugging, decisions citing memory, files
  with prior sessions). The v1.0 fallback rule (>1 file, >20 lines)
  is kept as a safety net.
- **Citation discipline.** When a session note's *Rationale* or *What
  I tried* references prior work, link to it by relative path.
  Filenames are the stable IDs — use them. Makes the audit trail
  navigable in PRs and on github.com.
- **Memory compression discipline.** If updating a memory note would
  push it past ~40 lines, the agent proposes a consolidation first.
  Keeps memory tight and skim-friendly.
- **Hygiene section.** Explicit list of content that does not belong
  in committed notes (API keys, customer names, local paths,
  ephemeral debugging IDs, PII). Once committed, `git revert` does
  not erase from history.

No frontmatter changes. No new file or directory layout. All v1.0
installations continue to work; the v1.1 installer detects v1.0 and
upgrades the AGENTS.md section in place.

The full design discussion is in
[`.agents/notes/sessions/2026-04-26T13-22-02Z_v1-1-release.md`](.agents/notes/sessions/2026-04-26T13-22-02Z_v1-1-release.md).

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
