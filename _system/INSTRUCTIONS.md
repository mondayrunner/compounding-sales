# Instructions — working in this repository

This is the central archive for sales moments, leads, deals, and post-sale follow-through. Everything is organized **per bow-tie side** (see below), and within a side, per deal in a date-stamped folder.

## Hard rule: always save everything

Any transcript, mail, document, contract, or invoice about a sales moment gets saved in the right deal folder. No exceptions. The folder is the source of truth; memory is not evidence.

## Folder convention (bow-tie structure)

Top-level folders encode **where on the bow tie** a deal sits. A deal folder changes side at most once in its life: at the close. Parking a quiet lead, and taking it out again, is not a change of side.

```
├── CLAUDE.md                  — agent manual (stays at root: Claude Code auto-loads it)
├── _system/                   — rulebook & reference (changes rarely)
├── _pipeline/                 — live trackers (change often)
├── acquisition/               — LEFT: open leads (target → negotiating)
│   └── YYYY-MM-DD-[short-id]/
├── clients/                   — KNOT PASSED: won, recurring/expanding
│   └── YYYY-MM-DD-[short-id]/
│       └── right-side.md      — REQUIRED: onboarding/first-impact/expansion/renewal
├── parked/                    — LEFT, on pause: open leads nobody has touched for 90 days
├── lost/                      — never won (walked away, no-go, soft-no without commitment)
├── churned/                   — won, then cancelled (right-side failure — learn from it)
├── events/                    — lead-gen moments worth reviewing: talks, webinars, meetups you
│                                gave. NOT for paid workshops — those are deals and live in
│                                acquisition/ (then clients/). Leads that emerge from an event
│                                get their own acquisition/ folder; the event review links to them.
└── partnerships/              — equity/shareholder constructions (not normal sales)
```

Inside every deal folder, regardless of side:

```
├── 00-STATUS.md               — current state + whose move + next action (required, on top)
├── transcript.md              — raw conversation (speech-to-text pasted 1:1, never edited)
├── review.md                  — honest post-call analysis
├── learnings.md               — meta-patterns for yourself (shorter than review.md)
├── mail.txt / mail-draft.md   — bare outgoing text / annotated draft
├── call-script.md             — phone script (upfront contract, planned questions)
├── update-YYYY-MM-DD.md       — status update when significant new info arrives
├── 01-, 02-, 03-…md           — chronological correspondence (oldest → newest)
└── Invoice-[number].pdf       — closing invoices, signed contracts
```

## The knot rule: when a folder changes side

- **`acquisition/` → `clients/`** when the knot is **fully** closed = all three: contract signed **and** first payment received **and** onboarding call scheduled. Then add `right-side.md` (template in `right-side-playbook.md`).
- **`acquisition/` → `lost/`** when the deal never closes. Note the reason in `00-STATUS.md`.
- **`clients/` → `churned/`** when a won client later cancels. Work through the offboarding checklist in `right-side-playbook.md` first. Keep the folder — it's the most instructive data you have.
- **`acquisition/` → `parked/`** when nothing has been written in the folder for 90 days and nobody said no. Same folder name. When the lead comes back to life, move it back to `acquisition/`.
- Move with `git mv` so history survives.

**Folder = side (changes once, at the close; `parked/` is a pause). `_pipeline/pipeline.md` = fine-grained stage (changes often).** Never duplicate.

## `00-STATUS.md` — the always-current top file

Every deal folder has one. The `00-` prefix keeps it on top in every file listing. Short and factual:

- **State:** 1–2 sentences on what's live
- **Ball with:** who moves next (them or you)
- **Next action:** concrete + date/deadline
- **Last updated:** date

On any new info: update STATUS first, then add the detail file.

## Chronological correspondence — `01-`, `02-`, `03-` prefix

For loose mail exchanges and updates without a fixed filename: number from oldest, combine with date: `01-2026-05-06-inbound-mail.md`. Highest number = newest.

## On every sales update

1. **Save the artifact** in the right deal folder.
2. **Update `_pipeline/pipeline.md`** — one dated Log entry (≤5 lines) + move/update the deal's row.
3. **Verifiability is the point**: if the user later asks "did I promise X?", the answer must be findable.

## On price questions / "did I commit to X?"

1. Search transcripts first: `grep -ri "<price or promise>" acquisition parked clients lost churned`.
2. Not in a transcript = **not proven verbally promised** (own review notes are indicative, not proof).
3. Not in a sent mail (`mail.txt`) = **not committed in writing**.
4. Report back along those three layers (verbal / written / own-note) so the user can pick the right route.

## On a new lead without a folder

- Create `acquisition/YYYY-MM-DD-[short-id]/` with today's date. New leads always start on the left.
- Short-id = readable: `acme-webshop-rebuild`, `jane-discovery`. Not just a surname.
- Add a row to `_pipeline/pipeline.md` under Active leads + a Log entry.

## What NEVER goes in this repo

- API keys, passwords, payment credentials.
- Bookkeeping receipts (those belong in your accounting flow).
- Personal notes unrelated to a deal.
- Live numbers copied from another system: recurring revenue, or whether an invoice is open or paid. Look those up where they live. Write the invoice number and amount, and a payment status only in a dated Log line.
