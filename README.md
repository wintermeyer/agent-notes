# agent-notes

**A shared brain for your team's AI agents. A paper trail for your
reviewers. All through `git`.**

Works with [Claude Code](https://claude.com/claude-code),
[OpenCode](https://opencode.ai), and any other agent that reads
`AGENTS.md`.

## Why CLAUDE.md is not a good fit for teams

`CLAUDE.md` (and its cross-tool sibling `AGENTS.md`) works great for
one developer. You write the rules; your AI follows them. Done.

On a team, three things break down:

1. **It's a single static document, written from one perspective.**
   When Alice teaches her Claude about the auth gotcha during a
   session, that knowledge lives in Alice's head until she opens a PR
   to edit `CLAUDE.md` by hand. Bob's Claude is still blank on the
   topic. Knowledge concentrates in whoever maintains `CLAUDE.md`
   instead of accumulating from everyone's sessions.

2. **It tells the AI what to do, but never records what the AI did.**
   When Bob's Claude refactors the billing module, the diff lands in
   a PR — but reviewers can't see what Bob actually asked, what
   Claude tried first, or why Claude landed where it did. The "why"
   evaporates the moment the session ends.

3. **It grows linearly and is loaded in full every session.** A 50 KB
   `CLAUDE.md` burns 50 KB on every turn, even if 90 % of it is
   irrelevant to the current task. As your team accumulates
   conventions, the cost compounds and the file becomes harder to
   skim.

`CLAUDE.md` is a single-developer tool. Teams need something different.

## A pattern teams already know: migrations

Rails developers have been here before — with database schemas. When
several people work on the same schema, no single person "owns"
`schema.rb`. Each contributes small, versioned, reviewable, ordered
deltas: `db/migrate/20260426120000_add_users.rb`. Anyone pulls the
latest, applies the migrations, and ends up with the same schema as
everyone else. The schema is assembled, decentralized, from many small
contributions over time.

agent-notes brings that pattern to your team's AI knowledge:

- **Memory notes** are small, versioned, reviewable contributions to
  the team's shared AI brain. One file per topic. Anyone — or
  anyone's AI — adds them when they learn something worth keeping.
- **Session notes** are small, versioned, reviewable contributions to
  the team's audit trail. One file per substantial AI session.
  Written by the AI itself before it yields control.
- Both ship through `git`. There is no `migrate` command — the AI
  reconciles its catalog automatically at the next session, and **git
  is the apply step**.

The mechanism is a deliberate echo of Rails migrations: timestamped,
reviewable in PRs, owned by no single person, picked up by everyone
on `git pull`. What we deliberately *dropped* from the analogy was
the apply ledger and `up`/`down` blocks — a teammate without an AI
agent must be able to edit a memory file by hand and have it Just
Work. The filesystem is the source of truth.

## What contributions look like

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
> https://github.com/wintermeyer/agent-notes/blob/v1.1/INSTALL.md

Your AI fetches `INSTALL.md` and follows the steps:

- Appends a protocol section to your `AGENTS.md`
- Creates `CLAUDE.md` (one line — an `@AGENTS.md` import for Claude
  Code)
- Creates `.agents/notes/memory/` and `.agents/notes/sessions/`
- Seeds an empty `INDEX.md`

Review the diff, commit. From the next session onward, the protocol
is in effect on every teammate's machine that pulls. No commands to
memorize. No tools to install. No CI step.

## How it stays small even as the team brain grows

This is the third gap `CLAUDE.md` leaves: even a perfectly-organized
`CLAUDE.md` grows linearly and reloads in full every session.
agent-notes is bounded:

- Only `INDEX.md` is read at session start (one short line per memory
  note).
- Memory bodies load on demand when their topic is relevant to the
  current task.
- Session notes never auto-load — the AI searches them only when
  needed (e.g. *"have we touched this file before?"*).
- `INDEX.md` itself auto-tiers as it grows: full descriptions up to
  50 entries → slug-only up to 200 → split into per-section indexes
  beyond that. The AI performs the transition; the human never picks
  a tier.

## How it stays cross-tool

The protocol lives in `AGENTS.md`, the cross-tool standard. Today:

- **Claude Code** — via a one-line `CLAUDE.md` that does `@AGENTS.md`
- **OpenCode** — native `AGENTS.md` support

Generic verbs throughout (read / write / list / search) — no
tool-specific primitives appear in the protocol, so any
`AGENTS.md`-aware agent can follow it on any operating system.

## How humans stay in control

You can edit any file under `.agents/notes/` by hand at any time. The
AI reconciles `INDEX.md` automatically the next session. There is no
ledger to update, no skill to invoke, no tool to install.

**The filesystem is the source of truth; INDEX is just a cached
catalog.** A teammate without an AI agent contributes to the team
brain the same way a Rails dev would write a migration by hand —
they edit a file, commit, push.

## What's in this repo

- [`SPEC.md`](SPEC.md) — the normative protocol (v1.0)
- [`INSTALL.md`](INSTALL.md) — step-by-step installer (your AI
  follows this)
- [`templates/`](templates/) — the files the installer creates
- [`examples/minimal/`](examples/minimal/) — bare layout
- [`examples/elaborate/`](examples/elaborate/) — realistic populated
  knowledge base
- [`CHANGELOG.md`](CHANGELOG.md) — semver history
- [`.agents/notes/`](.agents/notes/) — this repository dogfoods the
  spec; memory notes capture the design rationale, session notes
  capture each iteration

## Versioning

Each project's `AGENTS.md` snippet declares its protocol version in
the section heading: `## Team Notes Protocol (agent-notes v1.1)`. To
upgrade from an earlier v1.x, re-run the installer pointed at the new
tag — the installer performs the in-place section replacement
automatically. Always pin the installer URL to a tag (`v1.1`), not a
branch.

Current latest: **v1.1** ([changelog](CHANGELOG.md)).

## Background

agent-notes started as the answer to one question: *"what's the
equivalent of Ruby on Rails migrations, but for knowledge produced by
AI coding sessions?"* The structural choices — versioned,
reviewable, timestamped, decentralized files — come directly from
that lineage.

What we deliberately departed from: there is no apply step, no
ledger, no `up`/`down`. Those would have made the system fragile to
hand-edits and would have required a per-tool runtime. The full
design history is in [`.agents/notes/sessions/`](.agents/notes/sessions/).

Tip of the hat to the Rails community for working out the migration
pattern over twenty years.

## License

[MIT](LICENSE).
