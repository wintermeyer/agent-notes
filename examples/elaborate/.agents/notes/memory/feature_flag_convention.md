---
name: Feature Flag Convention
section: project
description: Flags live in config/flags.exs; remove within 2 weeks of full rollout
created: 2026-02-20
updated: 2026-04-10
---

Feature flags live in `config/flags.exs` and are read via
`Acme.Flags.enabled?/2`. Do not introduce new flag libraries.

Every flag has a TODO comment with a removal date. After a flag has
been at 100% rollout for two weeks, open a PR to delete the flag, the
old code branch, and the TODO. We do not keep "successful" flags around
"just in case."
