---
# Brief for the /frontend-beautify skill - see the note under this frontmatter.
# Every option below is shown with its default. Delete what you don't need;
# empty frontmatter (or none at all) is fine as long as the Goal names a page.

target: /                    # route path, or a view file like src/views/HomeView.vue

revisionRounds: 1            # 0 = critique only, apply nothing
                             # 1 = one pass applying accepted items (default)
                             # 2-3 = re-capture and re-consult between passes; stops early
                             #       once a round accepts nothing. 3 is the hard cap.
                             # Ignored entirely when humanDecision is on.

humanDecision: false         # true = you decide what gets applied, from a verified table
                             # of findings. Same as passing --human-decision.

seats:                       # OVERRIDES ONLY - any line you omit keeps its default from
                             # the skill's tools/config.json, where both seats are defined
                             # (designer = vision model, reviewer = code model). Listing
                             # one seat here does not disable the other.
  designer:
    model: gemini-3.5-flash  # see tools/config.json; model ids go stale fast
  reviewer:
    enabled: true            # false skips this seat entirely and saves free-tier quota
---

> **What this file is:** the *input* to the `/frontend-beautify` skill — not a plan. Each run
> takes one of these:
>
> ```
> /frontend-beautify "C:\path\to\docs\briefs\beautify-home.md"
> ```
>
> Copy it per page and edit the frontmatter and the sections below.

# Goal

What is wrong, and what "better" looks like. Be concrete and name the page. The designer seat
is given this text verbatim, so vague goals produce vague critiques.

Good: "The homepage feels cramped on mobile. The hero text and the nav sit too close together
at 390px, and the whole page reads as one dense block with no breathing room."

Poor: "Make the homepage nicer."

# Constraints

- The visual identity to preserve: palette, fonts, motifs, any signature interactions.
- Where changes should go (e.g. prefer editing design tokens over adding one-off classes).
- Hard limits: no new dependencies, no CSS framework changes, no new build steps.

# Out of scope

- Areas the run must not touch — shared header/nav, page copy, other routes.
- Anything you have already decided against, so a seat cannot re-open it.

# Notes

Anything else worth knowing: a specific element that bothers you, a page you want it to match,
a change you already tried and rejected. Optional, but the designer seat uses this.
