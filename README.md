# agent-notes

A versioned, cross-tool, cross-platform team knowledge base for projects
that use AI coding agents. Memory loads automatically at the start of
every session; session notes record what the agent did and why.
Maintained by the agent — humans never touch the bookkeeping.

Works with any agent that reads `AGENTS.md`: Claude Code, OpenCode, and
others.

## Why

When multiple developers use AI coding agents on the same project, two
problems compound:

1. **Team memory diverges.** Each developer's per-user agent memory is
   invisible to teammates. New hires inherit nothing.
2. **Agent-driven changes are hard to review and reproduce.** A diff in
   a PR doesn't say which prompts produced it, what was tried first, or
   why the agent made certain calls.

agent-notes solves both by committing a small, structured knowledge base
to the repository and making the agent maintain it.

## How it differs from "just put it in CLAUDE.md"

- **Bounded session-start cost.** Only a small INDEX is read at start;
  bodies load on demand. Session notes never load at start. INDEX
  itself auto-tiers as it grows (full descriptions → slug-only →
  sectioned).
- **Audit log.** Session notes record prompts and rationale alongside
  the diff in PRs.
- **Cross-tool.** Lives in `AGENTS.md` (with a one-line `CLAUDE.md`
  shim), so Claude Code, OpenCode, and any other AGENTS.md-aware agent
  follows the same protocol.
- **Cross-platform.** No shell scripts, no platform-specific paths. The
  one Windows footgun (`:` in filenames) is handled by the protocol.
- **No runtime, no plugin.** The "engine" is the agent's own file
  primitives.

## Quickstart

In your project, tell your agent:

> Install agent-notes per
> https://github.com/wintermeyer/agent-notes/blob/v1.0/INSTALL.md

The agent fetches `INSTALL.md`, follows the steps (creates `CLAUDE.md`,
appends a section to `AGENTS.md`, creates `.agents/notes/`, seeds
`INDEX.md`), and reports what changed. Review the diff and commit.

## What's in this repo

- [`SPEC.md`](SPEC.md) — the normative protocol (v1.0).
- [`INSTALL.md`](INSTALL.md) — step-by-step instructions any
  AGENTS.md-aware agent follows to install agent-notes in a target
  project.
- [`templates/`](templates/) — the three files the installer writes:
  the `AGENTS.md` snippet, the one-line `CLAUDE.md`, and the seed
  `INDEX.md`.
- [`examples/`](examples/) — `minimal/` shows the bare layout;
  `elaborate/` shows a populated knowledge base.
- [`CHANGELOG.md`](CHANGELOG.md) — semver history.
- [`.agents/notes/`](.agents/notes/) — this repository dogfoods the
  spec.

## Versioning and adoption

Each project's `AGENTS.md` snippet declares its protocol version in the
section heading: `## Team Notes Protocol (agent-notes v1.0)`. To upgrade
to a future v1.x, re-run the installer pointed at the new tag.

Always pin the installer URL to a tagged version (`v1.0`), not a branch.

## License

[MIT](LICENSE).
