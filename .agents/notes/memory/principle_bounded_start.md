---
name: "Design Principle: Bounded Session Start"
section: project
description: INDEX only at start; bodies lazy; sessions never auto-loaded
created: 2026-04-26
updated: 2026-04-26
---

Session-start cost must be O(1) in note-body size and independent of
session-note count. The agent reads only INDEX.md plus a directory
listing. Memory bodies load on demand. Session notes never load at
start; they are searched on demand.

INDEX itself auto-tiers (full descriptions → slug-only → sectioned) so
that even when memory grows past 50 / 200 entries, the catalog the
agent reads at start does not balloon.

Designs that load all memory at start, or maintain a session index,
violate this and will be rejected.
