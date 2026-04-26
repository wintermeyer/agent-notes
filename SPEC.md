# agent-notes Specification v1.0

A versioned, cross-tool, cross-platform team knowledge base for projects
that use AI coding agents (Claude Code, OpenCode, and any other tool that
reads `AGENTS.md`).

The protocol below is normative. Any agent that follows it implements
agent-notes v1.0. There is no runtime, no binary, no plugin; the protocol
is enforced by rules placed in the project's `AGENTS.md`.

## Goals

1. Give the agent shared, team-vetted context at the start of every
   session, without making the agent read everything.
2. Give the human a reviewable audit trail of agent-driven changes inside
   PRs.
3. Let humans edit the knowledge base by hand without breaking anything.
4. Require zero ongoing human bookkeeping.
5. Work identically on Windows, Linux, macOS.
6. Work with any agent that reads `AGENTS.md`.

## Artifacts

Two kinds of files, both committed to the project repo, both under
`.agents/notes/`:

- **Memory notes** (`/.agents/notes/memory/*.md`) — long-lived team
  context. Loaded into the agent at session start via a small INDEX.
- **Session notes** (`/.agents/notes/sessions/*.md`) — audit log of
  agent-driven work, written automatically at the end of substantive
  sessions, never auto-loaded.

## Protocol

### Memory — bounded loading at session start

At the start of every session:

1. Read `.agents/notes/memory/INDEX.md`.
2. List files matching `.agents/notes/memory/*.md`.
3. **Reconcile if needed** (most sessions: no-op):
   - File present, not in INDEX → read its frontmatter, append entry.
   - INDEX entry, file missing → remove entry.
   - Entry count crossed a tier threshold → perform the tier transition
     (see below).
   - Mention any reconciliation to the user at end of turn.
4. Do NOT read full memory bodies at start. Read a memory file only when
   its INDEX entry is directly relevant to the user's current request.

### Memory — when to write

When you learn something during a session that a teammate's agent should
also know — a non-obvious convention, a project decision, a gotcha that
isn't visible from the code — write or update the relevant file under
`.agents/notes/memory/` AND update `INDEX.md` in the same turn.

Frontmatter required:

```
---
name: <short title>
section: <project | feedback | reference | user>
description: <one line, used as the INDEX summary in tier 1>
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
---
```

`section` values mirror the user-memory convention used by Claude Code
(`project`, `feedback`, `reference`, `user`); other agents may use the
same vocabulary.

Mention the change at end of turn so the human can review before
committing. Do not commit on the human's behalf.

### INDEX tiering — bounded growth

Count the entries currently in INDEX (regardless of format). Apply the
matching tier:

#### Tier 1 — up to 50 entries

Single file, full descriptions:

```
# Memory Index (tier 1)

- [<Name>](<file>) — <one-line description>
```

#### Tier 2 — 51 to 200 entries

Single file, slug-only (description stays in the file's frontmatter and
is read on demand):

```
# Memory Index (tier 2)

- [<Name>](<file>)
```

#### Tier 3 — over 200 entries

Sectioned by `section` frontmatter into `INDEX_<section>.md` files; the
top-level `INDEX.md` becomes a directory of sections only:

```
# Memory Index (tier 3)

- [Project notes](INDEX_project.md) — <count> entries
- [Feedback](INDEX_feedback.md) — <count> entries
```

In tier 3, at session start read only the top-level `INDEX.md`. Read a
specific `INDEX_<section>.md` when the user's first message points to
that section, or when the relevant section is otherwise obvious from
context.

When entry count crosses a threshold during reconciliation, perform the
tier transition in the same turn: rewrite `INDEX.md` (and create
sectioned indexes if entering tier 3). Mention the tier change to the
human.

### Sessions — never loaded at start

Session notes are NOT read at session start. Search them on demand using
your tool's pattern-search capability against `.agents/notes/sessions/`
when:

- The user asks about prior work in this area, OR
- You're about to edit a file and want to check whether a recent session
  note discusses that file. Cheap heuristic: search session notes for
  the file path.

### Sessions — when to write

After completing any non-trivial change in a session — defined as: more
than one file edited, OR more than ~20 lines changed, OR a decision that
wasn't obvious from the code — write a session note before yielding
control back to the human.

Filename: `<UTC ISO timestamp>_<short-slug>.md`, where the timestamp
uses dashes (not colons) in the time component so Windows accepts the
filename. Example: `2026-04-27T09-30-00Z_inbox-sidebar-refactor.md`.

Frontmatter and template:

```
---
type: session
date: <ISO 8601 UTC>
files:
  - <path>
---

# <one-line summary>

## Prompts
1. <verbatim or close-paraphrase of each prompt the user gave this session>

## What I tried
<approaches considered, including ones rejected and why>

## Rationale
<why the final approach won>
```

For commit ranges and changed files, use `git` — it is cross-platform.
Do NOT use `cat`, `ls`, `find`, or other shell-specific commands; use
your own read / list / search primitives so the protocol works on
macOS, Linux, and Windows alike.

### Human direct edits

A human may create or edit any file under `.agents/notes/` with a plain
text editor. Nothing else needs updating: INDEX is reconciled
automatically by the agent at the next session start (see step 3 of
"Memory — bounded loading at session start").

This is a hard invariant of the spec: **the human is never required to
update INDEX, never required to invoke the agent, and never required to
run any tool**. The agent self-heals.

## Versioning

The spec follows semver:

- **Patch** (1.0 → 1.0.1): typo fixes, clarifications. No behavioral
  change.
- **Minor** (1.0 → 1.1): backward-compatible additions. Old projects
  continue to work without changes.
- **Major** (1.0 → 2.0): breaking changes. Migration document required.

Each project's `AGENTS.md` snippet declares its version in the section
heading: `## Team Notes Protocol (agent-notes v1.0)`. Agents and
installers detect the version from this heading.

## License

MIT.
