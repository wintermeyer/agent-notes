---
name: "Design Principle: Human Without Agent"
section: project
description: Editing notes by hand must Just Work; agent self-heals
created: 2026-04-26
updated: 2026-04-26
---

A human editing or creating any file under `.agents/notes/` directly
(via `vim`, an IDE, or any other tool) must NOT break the system. The
agent reconciles INDEX automatically at the next session start.

This rules out designs that rely on a separate ledger, on
agent-only-writable files, or on the agent being the source of truth
for note existence. The filesystem is the source of truth; INDEX is a
cached catalog.

Why this is non-negotiable: the alternative — the human has to invoke
the agent to add a memory entry — defeats the purpose of having a
shared knowledge base. People won't bother. Adoption fails.
