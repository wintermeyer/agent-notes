---
type: session
date: 2026-04-26T12:31:35Z
files:
  - README.md
---

# Add "Isn't this what my CLAUDE.md does?" FAQ to README

## Prompts

1. "But people will think 'But this is what my CLAUDE.md does!'. We
   have to abholen them."

(German "abholen" — literally "pick up", figuratively "meet someone
where they are." The user wanted the README to engage the reader's
existing mental model before pivoting to the new value.)

## What I tried

Three places considered for the rebuttal:

- A line in the opening tagline. Rejected — too compressed; the
  objection deserves a real answer, not a parenthetical.
- A bottom-of-page "Comparison" or "FAQ" section. Rejected — by the
  time a skimming reader scrolls there, they have already bounced
  thinking "this is just CLAUDE.md."
- A dedicated section right after the opening pitch, before "What you
  get." Chosen.

For the framing, considered:

- **Adversarial** ("CLAUDE.md is not enough because…"). Rejected —
  alienates readers who like their CLAUDE.md.
- **Complementary** ("CLAUDE.md is great. agent-notes adds three things
  alongside it"). Chosen. Validates the reader's existing setup, then
  shows the gap concretely.

The three differentiators chosen, in order of universal applicability:

1. Audit trail (works for any team, regardless of CLAUDE.md size).
2. Token efficiency as memory grows (matters once your CLAUDE.md is
   long, but framed in terms of growth so even small-CLAUDE.md teams
   see the trajectory).
3. Cross-tool support (matters if any teammate uses OpenCode etc.).

## Rationale

The objection "this is what CLAUDE.md does" is the single most likely
reason a Claude Code user bounces from the page. Addressing it head-on
in the second screen of the README — not at the bottom, not in a FAQ
nobody scrolls to — is the cheapest possible fix for the conversion
problem.

Framing as complementary rather than competitive matters because
agent-notes literally builds on CLAUDE.md (the installer creates a
one-line `@AGENTS.md` import). Telling the reader "throw away your
CLAUDE.md" would be both inaccurate and a tougher sell than "keep
yours, add ours alongside."
