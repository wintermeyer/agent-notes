# agent-notes

**Stop re-teaching your AI the same things. Make team knowledge stick.**

When you use Claude Code (or any AGENTS.md-aware agent) on a team
project, your AI starts every session blank. You re-explain the same
conventions: *"we use Clerk for auth, not bcrypt"*, *"always use the
existing `<.input>` component"*, *"tests must hit the real database."*
Your teammate's AI is just as blank — independently. Knowledge
evaporates after every session.

agent-notes fixes this. It commits a small, agent-maintained knowledge
base to your repo. Your AI reads it at the start of every session. When
the AI learns something new, it writes it down — for your future self
and for your teammates.

It also keeps an audit trail of agent-driven changes (which prompts
produced this diff? what did the AI try first? why did it land here?),
visible to every reviewer in the PR.

## "Wait — isn't this what my CLAUDE.md does?"

It's the first question everyone asks. Short answer: CLAUDE.md is a
great start, and agent-notes builds on it — it doesn't replace it.

**CLAUDE.md** (and its cross-tool sibling **AGENTS.md**) tells your AI
*what to do*: project conventions, do's and don'ts. Your AI reads the
whole file at the start of every session.

**agent-notes** adds three things CLAUDE.md alone doesn't give you:

1. **An audit trail of what the AI actually did.** Session notes record
   the prompts you used, what the AI tried, and what it rejected —
   visible in PR review alongside the diff. Your reviewer reads both.
   CLAUDE.md is forward-looking ("how to behave"); session notes are
   backward-looking ("what just happened, and why").

2. **Memory that doesn't bloat.** A long CLAUDE.md is loaded in full
   every session. agent-notes splits memory into one short file per
   topic with a small index. Only the index loads at session start;
   topic bodies load on demand. Your team can accumulate fifty memory
   notes and the session-start cost barely moves.

3. **Cross-tool support.** Claude Code reads `CLAUDE.md`; OpenCode and
   others read `AGENTS.md`. agent-notes lives in `AGENTS.md` (with a
   one-line `CLAUDE.md` shim that just says `@AGENTS.md`), so every
   agent on your project sees the same protocol — no duplication, no
   drift.

So: keep your CLAUDE.md. agent-notes adds a structured memory catalog
and a session log alongside it. If you already have project rules in
CLAUDE.md today, the installer leaves them in place and just adds the
new pieces.

## What you get

- **For you**: your AI knows your project's conventions on the first
  turn. No more *"by the way, we don't use HTTPoison"* every session.
- **For your team**: project knowledge lives in `git`, not in someone's
  local AI memory. New hires inherit it.
- **For reviewers**: session notes show prompts and rationale alongside
  the diff. You see not just *what* changed but *what the agent tried*
  and *why*.

## What it looks like

A **memory note** captures a long-lived team convention. It lives at
`.agents/notes/memory/auth_provider.md`:

```markdown
---
name: Auth Provider
section: project
description: We use Clerk; never roll our own
---

All authentication routes go through Clerk. Do not propose adding
bcrypt, argon2, or custom session middleware.

Why: Clerk handles SOC2 audit trails for us. Anything we roll
ourselves becomes the security team's problem to certify, which they
have no budget for.
```

A **session note** records what the AI did during a substantive
session. It lives at
`.agents/notes/sessions/2026-04-22T09-05-00Z_user-deletion-gdpr.md`
and gets reviewed as part of the PR:

```markdown
---
type: session
date: 2026-04-22T09:05:00Z
files:
  - lib/acme/accounts.ex
  - lib/acme/accounts/user.ex
  - priv/repo/migrations/20260422090300_add_deleted_at_to_users.exs
---

# Soft-delete users for GDPR right-to-erasure

## Prompts
1. "We need to support GDPR delete requests. Add user soft-delete."
2. "Make sure FK references are nilified, not cascade-deleted —
   we keep audit trails."

## What I tried
Considered hard-delete with archival to a separate table. Rejected
because legal requires the audit trail to remain queryable from the
same DB for 6 years.

## Rationale
GDPR-compliant erasure of personal data while preserving the
operational audit trail.
```

See [`examples/elaborate/.agents/notes/`](examples/elaborate/.agents/notes/)
for a realistic, populated knowledge base.

## Quickstart

In your project's terminal, tell your AI:

> Install agent-notes per
> https://github.com/wintermeyer/agent-notes/blob/v1.0/INSTALL.md

Your AI fetches `INSTALL.md` and follows the steps:

- Appends a protocol section to your `AGENTS.md`
- Creates `CLAUDE.md` (one line — an `@AGENTS.md` import for Claude
  Code)
- Creates `.agents/notes/memory/` and `.agents/notes/sessions/`
- Seeds an empty `INDEX.md`

Review the diff, commit. Done.

From the next session onward, the protocol is in effect. No commands to
memorize. No tools to install. No CI step.

## How it stays small

Token cost at session start is **constant in your note count**:

- Only `INDEX.md` is read at the start of a session (one short line per
  memory note).
- Memory bodies load on demand when their topic is relevant to the
  current task.
- Session notes never auto-load — your AI searches them only when
  needed (e.g., *"have we touched this file before?"*).
- `INDEX.md` itself auto-tiers as it grows: full descriptions up to 50
  entries → slug-only up to 200 → split into sections beyond that.

## How it stays cross-tool

The protocol lives in `AGENTS.md`, which is becoming the cross-tool
standard. Works today with:

- **Claude Code** — via a one-line `CLAUDE.md` that does `@AGENTS.md`
- **OpenCode** — native `AGENTS.md` support

Generic verbs throughout (read / write / list / search) — no
tool-specific primitives appear in the protocol, so any AGENTS.md-aware
agent can follow it.

## How humans stay in control

You can edit any file under `.agents/notes/` by hand at any time. The
AI reconciles `INDEX.md` automatically the next session. There is no
ledger to update, no skill to invoke, no tool to install. **The
filesystem is the source of truth; INDEX is just a cached catalog.**

## How it works under the hood

Curious about the design? The full protocol is in [`SPEC.md`](SPEC.md).
Highlights:

- One small INDEX.md catalog read at session start (cost is bounded).
- Memory bodies are lazy-loaded.
- Session notes are search-on-demand only — they can grow indefinitely
  without slowing anything down.
- Tier transitions (50 entries, 200 entries) are performed by the AI
  during routine reconciliation; you never decide which "tier" you're
  in.
- Cross-platform: no shell scripts; the one Windows footgun (`:` in
  filenames) is handled in the timestamp format.

## What's in this repo

- [`SPEC.md`](SPEC.md) — the normative protocol (v1.0)
- [`INSTALL.md`](INSTALL.md) — step-by-step installer (your AI follows
  this)
- [`templates/`](templates/) — the files the installer creates
- [`examples/minimal/`](examples/minimal/) — bare layout
- [`examples/elaborate/`](examples/elaborate/) — realistic populated
  knowledge base
- [`CHANGELOG.md`](CHANGELOG.md) — semver history
- [`.agents/notes/`](.agents/notes/) — this repository dogfoods the
  spec (memory notes capture the design rationale)

## Versioning

Each project's `AGENTS.md` snippet declares its protocol version in the
section heading: `## Team Notes Protocol (agent-notes v1.0)`. To
upgrade to a future v1.x, re-run the installer pointed at the new tag.
Always pin the installer URL to a tag (`v1.0`), not a branch.

## License

[MIT](LICENSE).
