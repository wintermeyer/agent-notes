# agent-notes Specification v1.1

A versioned, cross-tool, cross-platform team knowledge base for projects
that use AI coding agents (Claude Code, OpenCode, and any other tool that
reads `AGENTS.md`).

The protocol below is normative. Any agent that follows it implements
agent-notes v1.1. There is no runtime, no binary, no plugin; the protocol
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

Write or update a memory note when ANY of these happen:

- The user states a hard rule: *"we don't do X"*, *"always Y"*,
  *"never Z"*, or otherwise teaches a project convention.
- You discover a project convention from the code that isn't obvious
  from any single file (a pattern repeated across modules, a policy
  enforced via a wrapper, etc.).
- You make the same explanation twice in two different sessions on this
  project — that's a signal it belongs in shared memory.
- A teammate's session note reveals a convention you didn't know about;
  lift it into a memory note so it's discoverable at session start.

When you write or update, ALSO update `INDEX.md` in the same turn.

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

### Memory — keep notes short

Memory notes are read in full when relevant — keep them tight.

If you are about to update a memory note and the result would exceed
~40 lines, first propose a consolidation: collapse redundant rationale,
keep one canonical example, archive historical detail under a `## Notes`
section. **The lead 20 lines are what teammates actually skim — keep
them sharp.**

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

### Sessions — bounded search on demand

Session notes are NOT read at session start. When you need them (see
write triggers below for when to also *search*), search them in three
passes (cheapest first):

1. **Filename glance** — list files matching
   `.agents/notes/sessions/*.md`. The timestamp + slug often answers the
   question on its own; no further read needed.
2. **Frontmatter scan** — for files whose filename suggests relevance,
   search (`Grep` / equivalent) for the query against the top of the
   file: the `files:` block and the `# title` line. Cheap; surfaces
   relevance without bodies.
3. **Full read** — only on the 1–3 best matches from step 2.

If a literal search returns zero matches and you believe the topic is
likely covered, retry with 2–3 variant phrasings or related terms before
concluding nothing exists. (Synonym fallback — pure-prompt approximation
of semantic search.)

Search session notes when:

- The user asks about prior work in this area.
- You're about to edit a file and want to check whether a recent session
  note discusses it (cheap heuristic: search session notes for the file
  path).
- You're about to make a decision that a session note's *Rationale* may
  have already documented.

### Sessions — when to write

Write a session note when ANY of these happen:

- You rejected an approach and chose another (record both in *What I tried*).
- A debugging path took more than two turns to resolve.
- You read a memory note to make a decision (cite it in *Rationale*).
- You touched a file that has a prior session note (link to it).
- More than one file was edited, OR more than ~20 lines changed (the
  v1.0 fallback rule, kept as a safety net).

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

### Citing prior work

Filenames are stable identifiers — use them.

When a session note's *Rationale* or *What I tried* references prior
work, link by relative path:

```
The two-deploy migration pattern (memory:
[`db_migration_workflow`](../memory/db_migration_workflow.md))
was followed.
```

Same for cross-references between session notes:

```
Continues the refactor started in
[`2026-04-15T14-22-00Z_extract-billing-context`](2026-04-15T14-22-00Z_extract-billing-context.md).
```

This makes the audit trail navigable in PR diffs and on github.com.

### Hygiene — what not to commit

Notes are committed to the repo. Some content does not belong:

- API keys, secrets, tokens.
- Customer or user names that are not already public.
- Full stack traces with local-machine paths.
- Ephemeral debugging IDs (request IDs, session IDs from local testing).
- Personally identifying information beyond what already lives in the
  codebase.

If any of these would appear in a session note's *Prompts*, *What I
tried*, or *Rationale*, redact before writing. The repo is the source
of truth — once committed, even a `git revert` leaves the content in
history.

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

- **Patch** (1.1 → 1.1.1): typo fixes, clarifications. No behavioral
  change.
- **Minor** (1.1 → 1.2): backward-compatible additions. Old projects
  continue to work without changes.
- **Major** (1.x → 2.0): breaking changes. Migration document required.

Each project's `AGENTS.md` snippet declares its version in the section
heading: `## Team Notes Protocol (agent-notes v1.1)`. Agents and
installers detect the version from this heading.

### Changes from v1.0

All v1.0 installations continue to work unchanged. v1.1 adds:

- **Three-layer search pattern for sessions** with synonym fallback.
- **Concrete capture triggers** for memory and session notes (replacing
  vague "non-trivial" language; the old fallback rule is retained).
- **Citation discipline** — session notes link to prior memory and
  session notes by relative path.
- **Memory compression discipline** — propose consolidation before a
  memory note exceeds ~40 lines.
- **Hygiene section** — explicit list of content that does not belong
  in committed notes.

No frontmatter changes. No new file or directory layout. Existing notes
remain valid.

## License

MIT.
