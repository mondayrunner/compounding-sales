---
name: pipeline-review
description: >
  The weekly/monthly pipeline sweep. Use when the user asks for a pipeline review,
  "how's my pipeline", "weekly review", "what's stale", "where do I stand", or on a
  recurring schedule. Reviews both bow-tie sides plus the commitments backlog, and
  mines cross-deal patterns.
---

# Pipeline review — the sweep

Read `_pipeline/pipeline.md`, `_pipeline/commitments-backlog.md`, and every `00-STATUS.md`. Then report on five things, in this order:

## 1. Stale balls

For every active deal: who holds the ball, and since when?

- **Ball with user + older than 3 days** → top of the report. These are self-inflicted losses; list the concrete action each one needs today.
- **Ball with them + past the check-back date** → decide per deal: one friction-free nudge, or close the file. A "maybe" dragging past two check-backs is a soft no — say so. Closing a file is a win for the pipeline, not a failure.
- **Status file last-updated > 14 days** on an active deal → flag as untracked, ask what happened.
- **Nothing written in the folder for 90 days** → propose moving it to `parked/`. If they said no, it goes to `lost/` instead.

## 2. The knot check

Any deal marked won or celebrating a "verbal yes": is the knot actually closed (contract + payment + onboarding scheduled)? List what's missing per deal. Verbal yes older than a week without written confirmation → that's the next action, today.

## 3. Right-side health

For every client in `clients/`:

- Is `right-side.md` present and filled in? (Missing = create it now.)
- Is the first-impact target date set, and is it on track? Past due → recovery mode, name it.
- Are check-ins calendar-blocked? Any churn risk flags (silence, late payment, key person gone)?
- Any folder in `churned/` whose offboarding checklist (`_system/right-side-playbook.md`) isn't finished?
- Any client past first impact without an expansion conversation → that's the easiest revenue in the whole report; suggest the opener.

## 4. The leak

From `commitments-backlog.md`: total value given away vs. received. Compare with the last review — growing or shrinking? Every open-ended commitment without an end date gets one proposed today.

## 5. Pattern mining (the compounding step)

Across recent `review.md` and `learnings.md` files:

- Which anti-patterns fired most? Trend per pattern (improving / flat / worsening).
- Any *new* repeated mistake (≥2 deals) not yet in `_system/anti-patterns.md` → propose it.
- Any pattern clean for 10+ reviewed calls → propose moving to "Beaten".
- One sentence the user should pin above their desk this week, derived from the data — not generic advice.

## Output

Lead with the single most important number or fact (e.g., "Three deals have been waiting on you for 5+ days"). Then the five sections, short. End with **today's top 3 actions**, each with deal name and ball-holder. Update the Log in `_pipeline/pipeline.md` with a dated one-liner that the review happened and what the top finding was.
