---
name: call-review
description: >
  Save and honestly review a sales call transcript. Use when the user pastes a call
  transcript, shares a recording transcription, says "review this call", "new session",
  or shares any conversation with a prospect, client, or lead. Also use when the user
  shares a sales-related email thread that needs the same honest treatment.
---

# Call review — the compounding loop

A transcript arrived. Run this sequence in order; the order is the method.

## 1. Save first

- Identify the counterparty. Grep `acquisition/ parked/ clients/ lost/ churned/` for their name.
- Existing deal → save into that folder. New → create `acquisition/YYYY-MM-DD-[short-id]/` (today's date).
- Write `transcript.md`: the raw text, verbatim, 1:1. Add only a small header (date, counterparty, context, source). **Never edit, summarize, or clean up the transcript itself** — it's evidence.

## 2. Load context — in this order

1. `_system/anti-patterns.md` — the user's known recurring mistakes.
2. `_pipeline/pipeline.md` — is this deal already tracked? What was the last state?
3. `_system/offer-catalog.md` — the only offers/prices that exist.
4. The deal folder's earlier files, if any.
5. **Only after forming your own read:** the user's own notes about this call, if they shared any. Sellers grade their own calls about a letter too high — don't adopt their frame before you have your own.

## 3. Write `review.md`

Structure:

- **Header:** date, outcome in one line, **grade (A–F, with plus/minus)**.
- **What this conversation was** — 3–5 lines of context a future reader needs.
- **What went well — and keep doing.** Real wins, named specifically. If the user beat one of their anti-patterns, celebrate it explicitly; that's how behavior sticks.
- **What went wrong.** For each point: quote the transcript line, name the anti-pattern if one fired ("Pattern #2 fired here: …"), explain the cost, give the fix as something sayable — exact words, not "be clearer."
- **The honesty checks, always:**
  - What did the user **give away** before commitment? (count the substantive ideas)
  - What did the user **fail to ask**? (pain quantified? budget attached to *this* deal? decision process? next step with a date?)
  - Was there an **easy yes**? No pushback = flag it, prescribe a commitment check.
  - Is the quoted price **attached to this deal** or only mentioned as a menu? Menu ≠ agreement — the confirmation mail must close that gap.
- **Open points** from the conversation (unconfirmed attendees, vague dates, second leads hiding in the call).
- **Next action:** one concrete step, with date and ball-holder.

## 4. Write `learnings.md`

Max 5 numbered meta-points: patterns worth carrying to *other* deals. Shorter than the review. These feed step 6.

## 5. Update the trackers

- `00-STATUS.md` in the deal folder: state, ball-with, next action + date, last-updated.
- `_pipeline/pipeline.md`: one dated Log entry (≤5 lines, link to folder) + add/update the deal's row in the correct table. A verbal yes is **not** a win — mark it *verbal — confirmation pending*.

## 6. Compound

Search past `review.md` and `learnings.md` files for the mistakes found today. Same mistake in ≥2 deals and not yet in `_system/anti-patterns.md`? **Propose the new pattern** (name, what it looks like, why, how to check). On confirmation, append it. Also: if a listed pattern hasn't fired in 10+ reviewed calls, propose moving it to "Beaten".

## 7. Report to the user

Lead with the grade and the one thing that matters most. Then: what went well, what fired, the next action. Honest, specific, never cruel — every criticism is a correction for the next call, with the exact words to use.
