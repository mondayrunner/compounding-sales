# Right-side playbook — after the deal is won

> Source thinking: the bow-tie revenue model (Winning by Design). The signed deal is **not** the finish — it's the middle. 80%+ of contract value sits on the right: onboarding → first impact → expansion → renewal. Solo operators fail on the right side not because delivery is bad, but because that side isn't systematized. This document is the system.

## The rule: folder = side, pipeline = stage

- A **folder** encodes the bow-tie **side** and changes at most once per deal (at the close).
- **`_pipeline/pipeline.md`** tracks the fine-grained **stage**, including Onboarding → First Impact → Expansion → Renewed.

## When a folder changes side (the knot)

The knot is only fully closed on **all three**: contract signed **and** first payment received **and** onboarding call scheduled. Not two out of three. At that moment: `git mv acquisition/<deal> clients/<deal>` and add `right-side.md`.

- Never won, walked away on the left → `lost/`
- Won, later cancelled → `churned/` (a right-side failure — study it, and work through the offboarding checklist below)

## Required in every `clients/` folder: `right-side.md`

Lightweight, one file. Not a six-document apparatus nobody maintains. Copy the block below and fill it in concretely (no "we'll see"):

```markdown
# Right-side — [client]

## Onboarding (knot fully closed = all three)
- [ ] Contract signed
- [ ] First payment received
- [ ] Onboarding call scheduled: [date]

## First impact (the renewal anchor — define it ON the onboarding call)
- Definition of success at 90 days: [concrete, measurable result the client can point at]
- Target date: [signing date + 90d]

## Check-in cadence (calendar-blocked at signing, not reactive)
- [date] — [about what]
- [date] — …

## Expansion routes (pre-defined, passively monitored — trigger AFTER first impact)
- [route 1: bigger scope / second team / new use case / tier up-shift]
- [route 2]

## Renewal
- Renewal date: [end of term]
- NRR note: [expansion/contraction vs. start]

## Risk flags
- [churn signals: silence, late payment, key person leaving, scope frustration]
```

## The three right-side phases

1. **Onboarding** — get the client to their first meaningful interaction with what you deliver, fast. Every day between signing and first value is a day doubt can grow. Same sequence for every client; improvise nothing.
2. **First impact** — the moment the client can point at something concrete your work made possible. Reached within 90 days → renewal odds high. Missed → recovery mode, and recovery is expensive. Define first impact **explicitly** on the onboarding call.
3. **Expansion** — the easiest commercial conversation that exists, *if* triggered by a client result: "now that you see this working, what's next?" Feels like service, not sales. Pre-define the routes per client type.

## Offboarding — when a client leaves

A cancellation is **one finished session**, not a loose thread that hangs around for months. Do it in one go, in this order:

1. **Stop the subscription** in your payment system, before any other handling. Until you do, it keeps sending invoices.
2. **Work out the final settlement before you create an invoice:** remaining term, notice period, discounts. Check it against the contract.
3. **Send one final invoice.** Check the line descriptions and the tax before you finalize it.
4. **Invoice wrong? Correct it the same day** with a credit note. Marking it uncollectible is not the same as crediting it; ask your accountant how each one counts for revenue and tax.
5. **Write down the end dates:** hosting, domains, mailboxes, access, and who takes over what.
6. **Move the folder to `churned/`** and move the pipeline row, with the reason they left.
7. **Close the file only when the final invoice is paid.**

Signs that an offboarding isn't finished: a cancelled client with an active subscription, or a name in `churned/` that still has an unpaid invoice.

## The solo-operator constraint

The right side collapses whenever the left side gets busy. The mitigation is systemization, not more hours:

- Every client gets the same documented onboarding sequence.
- Check-ins are calendar-blocked at signing, never scheduled reactively.
- Expansion triggers are pre-defined and passively monitored — the client shouldn't have to raise their hand.
