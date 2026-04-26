---
name: Tests Hit Real DB
section: feedback
description: Integration tests must hit real Postgres, not mocks
created: 2026-03-22
updated: 2026-03-22
---

Do not mock the database in integration tests. Use the test Postgres
instance via the existing `DataCase`.

Why: a mocked-DB test passed on a migration that broke in prod when it
hit real foreign-key constraints. Mocking obscured the failure mode.
