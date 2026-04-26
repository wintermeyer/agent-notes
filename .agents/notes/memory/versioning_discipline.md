---
name: Versioning Discipline
section: project
description: Each AGENTS.md snippet declares its spec version
created: 2026-04-26
updated: 2026-04-26
---

The protocol section in a target project's `AGENTS.md` MUST start with
a heading that declares the spec version, e.g.:

    ## Team Notes Protocol (agent-notes v1.0)

This is how installers detect existing installs (for idempotency) and
how agents and humans know which spec version the project is on.

Spec changes follow semver: 1.x is backward-compatible (installer
re-runs in place); 2.x requires a dedicated upgrade document.

Always pin installer URLs to a tag (`v1.0`), never to a branch
(`main`). Tags are immutable; branches change.
