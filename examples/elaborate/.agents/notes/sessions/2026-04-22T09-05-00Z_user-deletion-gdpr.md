---
type: session
date: 2026-04-22T09:05:00Z
files:
  - lib/acme/accounts.ex
  - lib/acme/accounts/user.ex
  - priv/repo/migrations/20260422090300_add_deleted_at_to_users.exs
  - test/acme/accounts_test.exs
---

# Soft-delete users for GDPR right-to-erasure

## Prompts

1. "We need to support GDPR delete requests. Add user soft-delete."
2. "Make sure FK references are nilified, not cascade-deleted — we keep
   audit trails."

## What I tried

Considered hard-delete with archival to a separate table. Rejected
because legal requires the audit trail to remain queryable from the
same DB for 6 years.

Implemented `deleted_at` timestamp + `Accounts.delete_user/1` that
nilifies foreign keys (per the prompt) and scrubs PII fields in place
(`email`, `name`, `phone`).

## Rationale

GDPR-compliant erasure of personal data while preserving operational
audit trail. The two-deploy migration pattern (memory:
`db_migration_workflow.md`) was followed for adding the `deleted_at`
column.
