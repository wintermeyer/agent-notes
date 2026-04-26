---
type: session
date: 2026-04-26T12:27:53Z
files:
  - README.md
---

# Rewrite README to lead with problem and concrete examples

## Prompts

1. "When I go to https://github.com/wintermeyer/agent-notes I don't
   understand right away what this tool is good for. Can you fix that
   and maybe add an example? It should be easy to understand the
   benefits for everybody."

## What I tried

The previous README opened with: *"A versioned, cross-tool,
cross-platform team knowledge base for projects that use AI coding
agents."* Accurate but jargon-dense — nobody landing cold on the page
gets the benefit in the first sentence.

Considered three openers:

- **Feature list** ("Versioned. Cross-tool. Cross-platform.") — same
  failure mode as the original.
- **Architecture diagram** — too abstract for a v1 reader; the value is
  experiential, not structural.
- **Concrete scenario** — chosen. Lead with the everyday pain
  (re-explaining the same conventions every session) so the reader
  recognizes themselves before the solution is named.

For "show what it looks like," considered:

- A code diagram of how memory and sessions flow between team members
  (skipped — abstract).
- Screenshots of a PR review with a session note (skipped — not
  reproducible from a fresh repo, and adds image hosting concerns).
- **Two literal markdown examples — one memory note, one session
  note** (chosen). Lets the reader picture the artifact without
  installing anything.

## Rationale

A README's job on the first scroll is to make the reader say *"oh, I
have that problem."* Lead with the scenario, then name the fix in
plain English, then show what the fix looks like. The technical
properties (versioning, cross-tool, token-bounded) move below the fold
where curious readers find them.

This keeps the SPEC unchanged and does not require a v1.0.1 patch
release. README is a docs surface; the v1.0 tag continues to point at
the URL-pinning commit so the install URL stays stable.

This session note demonstrates the protocol in action: the README
change is non-trivial (>20 lines), so a session note is recorded
before yielding control. Reviewers see this file in the PR alongside
the diff.
