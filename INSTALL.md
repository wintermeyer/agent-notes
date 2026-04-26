# agent-notes — Installer (v1.1)

Follow these steps when a user asks you to install agent-notes in their
project. Use your own read / write / list / fetch primitives — no shell
scripts. Do not commit on the user's behalf.

If you are reading this file inside the `agent-notes` repository itself,
the user is likely setting up a different project. Ask which directory is
the install target.

## Steps

### 1. Verify project root

Confirm the current directory is the root of a git-tracked project (look
for a `.git/` directory). If not, ask the user to confirm or to move to
the right directory.

### 2. AGENTS.md

Fetch the snippet:
`https://raw.githubusercontent.com/wintermeyer/agent-notes/v1.1/templates/AGENTS.md.snippet`

(If installing from a local checkout instead of the network, read
`templates/AGENTS.md.snippet` from the local agent-notes repo.)

Detect the existing protocol section in the project's `AGENTS.md`,
which will start with one of:

- `## Team Notes Protocol (agent-notes v1.1)` — already current; skip
  this step (no-op).
- `## Team Notes Protocol (agent-notes v1.0)` — present from an earlier
  install; remove the section (from that heading through the next `## `
  heading at the same level, or end of file) and append the v1.1
  snippet in its place. Mention the upgrade to the user.
- No matching heading present and `AGENTS.md` exists → append the
  snippet, separated by a blank line.
- `AGENTS.md` does not exist → create it from the snippet.

### 3. CLAUDE.md

- If `CLAUDE.md` exists at the project root: ensure its first non-empty
  line is `@AGENTS.md`. If missing, prepend it followed by a blank line.
- If `CLAUDE.md` does not exist: create it with a single line:
  `@AGENTS.md`.

(OpenCode and other AGENTS.md-aware agents do not need `CLAUDE.md`. The
file exists only so Claude Code, which prefers `CLAUDE.md`, also picks
up the protocol.)

### 4. Directories

Create `.agents/notes/memory/` and `.agents/notes/sessions/` if they do
not already exist. Use your own filesystem primitives (no `mkdir` shell
calls — they vary across platforms).

### 5. Seed INDEX

If `.agents/notes/memory/INDEX.md` does not exist, create it from
`templates/INDEX.md.seed` (fetch from the v1.1 tag, or read locally).

### 6. Sessions placeholder

If `.agents/notes/sessions/` is empty, create `.agents/notes/sessions/.gitkeep`
as an empty file so Git tracks the directory.

### 7. Report

Tell the user exactly which files were created, modified, or upgraded.
End with one of:

> Installed agent-notes v1.1. Review the changes and commit when ready.

— or, if the previous install was v1.0:

> Upgraded agent-notes v1.0 → v1.1. The protocol section in AGENTS.md
> was replaced; existing notes under `.agents/notes/` are unchanged
> and fully compatible. Review the changes and commit when ready.

Do not stage and do not commit.

## Idempotency

Re-running this installer must be a no-op for any step whose result is
already present:

- Step 2 detects the v1.1 heading and skips append; detects v1.0 and
  performs an in-place upgrade.
- Step 3 detects the `@AGENTS.md` line and skips prepend.
- Steps 4–6 skip if files / directories already exist.

## Upgrades

To upgrade from v1.0 to v1.1: run this installer (it performs the
in-place section replacement automatically). Existing memory and
session notes remain valid; v1.1 adds new behavior rules but does not
change frontmatter or directory layout.

For a hypothetical 2.x upgrade, follow the dedicated `UPGRADE-2.0.md`
document (does not exist yet).

## Trust note

Whoever runs the installer is trusting the URL it fetches. Always pin to
a tagged version (e.g. `v1.1`), not a branch (`main`). Tagged versions
are immutable; branches can change.
