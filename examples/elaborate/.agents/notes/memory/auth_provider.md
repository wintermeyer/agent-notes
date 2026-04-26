---
name: Auth Provider
section: project
description: We use Clerk; never roll our own
created: 2026-03-04
updated: 2026-03-04
---

All authentication routes go through Clerk. Do not propose adding
`bcrypt`, `argon2`, custom session middleware, or any other home-grown
auth.

Why: Clerk handles SOC2 audit trails for us. Anything we roll ourselves
becomes the security team's problem to certify, which they have no
budget for.
