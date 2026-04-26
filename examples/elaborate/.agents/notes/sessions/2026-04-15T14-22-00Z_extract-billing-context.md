---
type: session
date: 2026-04-15T14:22:00Z
files:
  - lib/acme/billing.ex
  - lib/acme/billing/invoice.ex
  - lib/acme/billing/subscription.ex
  - lib/acme_web/live/billing_live.ex
  - test/acme/billing_test.exs
---

# Extract Billing context out of Subscriptions

## Prompts

1. "Billing logic is scattered across Subscriptions and the LiveView.
   Extract a Billing context."
2. "Move the invoice generation too — it's currently inline in the
   subscription module."

## What I tried

First attempt put `Invoice` as a schema under `Subscriptions`. Rejected
because the long-term plan is to bill non-subscription items (one-off
charges) and `Subscriptions` would have been a misleading parent.

Second attempt: standalone `Acme.Billing` context with `Invoice` and
`Subscription` schemas inside it. Kept.

## Rationale

Matches the team rule "context boundaries follow business domains, not
schema cardinality." The non-subscription billing roadmap (per
`feature_flag_convention.md` plus team Slack discussion) makes a
shared `Billing` context the right grouping now, not later.
