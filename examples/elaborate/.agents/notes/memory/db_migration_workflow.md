---
name: DB Migration Workflow
section: project
description: Two-phase deploys for non-null columns
created: 2026-03-12
updated: 2026-04-02
---

Adding a NOT NULL column to a populated table requires two deploys:

1. Deploy 1: add the column as nullable, with backfill.
2. Deploy 2: add the NOT NULL constraint after the backfill is verified.

Why: a single-deploy NOT NULL on a 50M-row table broke prod last
quarter when the backfill ran during peak traffic.
