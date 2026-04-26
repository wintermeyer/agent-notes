---
type: session
date: 2026-04-26T12:42:31Z
files:
  - README.md
---

# Restructure README around team gap and migrations analogy

## Prompts

1. "We must start with the 'Why CLAUDE.md is not a good fit for teams'
   and than we should involve the migrations idea where we describe
   how de-centralized teams can use this mechanism to work together."

## What I tried

The previous README opened with "Stop re-teaching your AI the same
things" — a relatable individual pain point — and addressed the
"isn't this just CLAUDE.md?" objection in a FAQ section midway down.
The migrations lineage was absent (only proposed for a brief footnote
near the License).

The user reframed the audience. The product is for *teams*. The lead
should be the team gap — what `CLAUDE.md` does *not* do for groups —
and the migration analogy should be elevated from "background credit"
to the core explanation of how decentralized teams use the mechanism.

Considered three structures for the new opener:

- **Single-developer pain restated for teams** ("Now multiply your
  re-teaching by N teammates"). Rejected — leads with a problem the
  reader doesn't care about as much as the team-coordination one.
- **Direct comparison table** (CLAUDE.md vs agent-notes columns).
  Rejected — feels adversarial; the FAQ revision had already moved
  away from that framing.
- **Three-bullet teardown of where `CLAUDE.md` falls down on teams**
  (single perspective; no audit trail; loaded in full every session).
  Chosen. Each bullet names a concrete failure mode any team lead
  recognizes from their own week.

For the migrations section, considered:

- **Just an analogy, no concrete file naming.** Rejected — Rails devs
  want to see the timestamp filename pattern to know it's a true
  echo, not just a marketing comparison.
- **Full mechanism comparison table** (`db/migrate/*.rb` vs
  `.agents/notes/*.md`). Rejected — too much weight; this is the
  middle of the README, not a spec section.
- **Prose with one concrete `db/migrate/...` filename, then the
  three-bullet mapping (memory / sessions / git-as-apply-step).**
  Chosen. Concrete enough for Rails folks; brief enough for the
  rest.

Explicitly named the *deliberate departures* from Rails (no apply
step, no ledger, no `up`/`down`) so a Rails reader doesn't go hunting
for a `migrate` command and bounce. This matters: the previous draft
of a "Background" footnote would have put that disclaimer at the
bottom, where the reader has already formed the wrong expectation.

Removed in this rewrite:
- The "Stop re-teaching your AI the same things" tagline (replaced
  with a team-first one).
- The "Wait — isn't this what my CLAUDE.md does?" FAQ section
  (absorbed into the new opener; the same three points appear in a
  stronger frame).
- The "What you get" three-bullet section (the new opener covers the
  team and reviewer angles; the individual angle is no longer the
  lead).

Added:
- "Background" section near the bottom that credits the Rails
  community explicitly and points to `.agents/notes/sessions/` for
  full design history.

## Rationale

The product's primary audience is teams adopting AI coding agents,
not individual developers. The lead should reflect that audience.
`CLAUDE.md` is a perfectly good single-developer tool — saying so up
front is honest and disarms the "you're trash-talking my workflow"
reaction.

The Rails migrations frame does double duty: it gives team leads a
familiar mental model for *why* small versioned files in `git` solve
the decentralization problem (they have lived through this pattern
working on schemas), and it credits the lineage that shaped
agent-notes' structure. Putting the analogy in the middle of the
README — not as a footnote — signals that it is a load-bearing piece
of the design, not a marketing afterthought.

The deliberate departures (no apply step, no ledger) are stated up
front in the migrations section, not at the bottom. A Rails reader
who notices the pattern but cannot find `mix migrate` would
otherwise bounce thinking the README oversold the analogy.
