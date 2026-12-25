# Compounding Sales

**A file-based sales operating system for AI coding agents.** Every call you review makes the next one better.

No CRM. No SaaS. Just folders, markdown files, and an AI agent (Claude Code, Cursor, or any agent that reads project instructions) that acts as your honest sales coach — one that remembers every deal, every mistake, and every pattern you keep repeating.

## Why this exists

If you're a solo founder, freelancer, or consultant, your "CRM" is probably your memory plus a vague feeling that you said *something* about price on that call. That fails in two ways:

1. **You can't verify anything.** "Did I actually promise that?" Without a transcript on disk, you'll never know — and you'll cave in the renegotiation.
2. **You don't compound.** You make the same selling mistake in March that you made in January, because nothing connects the two calls.

CRMs don't fix this. They store *fields* (deal size, stage, close date). They don't store *judgment* — what you gave away for free, which question you didn't ask, why that "easy yes" turned into a ghost. This repo stores judgment, and an AI agent applies it to your next call.

## How it works — the compounding loop

```
 record a call          →   paste the transcript into your agent
 the agent saves it     →   verbatim, in the right deal folder (evidence, not vibes)
 the agent reviews it   →   honest, against YOUR known anti-patterns — before reading your own rosy notes
 patterns accumulate    →   a mistake spotted in 2+ deals becomes a named anti-pattern
 next call is checked   →   against the grown list. The system gets sharper with every deal.
```

That last step is the whole point. After ten reviewed calls, your agent knows things about your selling behavior that no generic sales advice can: *you* under-price when a friend is across the table, *you* start architecting solutions in discovery, *you* read silence as agreement. It flags those — by name — in review #11.

## Quickstart

```bash
# 1. Use this template (keep YOUR copy private — it will contain client data)
gh repo create my-sales --template mondayrunner/compounding-sales --private --clone
cd my-sales

# 2. Open your agent
claude

# 3. Fill in your context (the agent will walk you through it)
#    - _system/offer-catalog.md     → your actual packages and prices
#    - _system/anti-patterns.md    → starts with 5 universal ones; yours get added over time
#    - _system/free-advice-policy.md → your rules for friends & warm intros

# 4. After your next sales call, paste the transcript and say:
#    "review this call"
```

The included skills (`.claude/skills/`) make `review this call`, `new lead`, and `pipeline review` first-class commands in Claude Code. Other agents start at `AGENTS.md`, which points to the same manual and procedures.

## The structure — folders are the bow tie

Deals are organized by **bow-tie position** (the [Winning by Design](https://winningbydesign.com/) revenue model: the signed deal is the *middle* of the journey, not the end — most lifetime value sits on the right side).

```
compounding-sales/
├── CLAUDE.md                  ← agent operating manual (loaded automatically by Claude Code)
├── AGENTS.md                  ← points other agents (Cursor, Codex) to the same manual
├── _system/                   ← your rulebook (changes rarely)
│   ├── INSTRUCTIONS.md        ← folder conventions, file types, the knot rule
│   ├── anti-patterns.md       ← YOUR recurring selling mistakes — the compounding asset
│   ├── offer-catalog.md       ← your packages & prices (so the agent never invents offers)
│   ├── free-advice-policy.md  ← rules for friends, ex-students, warm intros
│   └── right-side-playbook.md ← post-sale SOP: onboarding → first impact → expansion → renewal
├── _pipeline/                 ← live trackers (change often)
│   ├── pipeline.md            ← dated log + one table per bow-tie stage
│   └── commitments-backlog.md ← free/barter promises you're still bleeding time on
├── acquisition/               ← LEFT side: open leads, one dated folder per deal
├── clients/                   ← KNOT passed: won deals (each gets a right-side.md)
├── parked/                    ← open leads that went quiet for 90 days (move back any time)
├── lost/                      ← never won (left-side exit)
├── churned/                   ← won, then cancelled (right-side failure — study these)
├── events/                    ← lead-gen moments you reviewed: talks, webinars, meetups (a *paid* workshop is a deal → acquisition/)
├── partnerships/              ← equity / shareholder constructions (not normal sales)
└── _example/                  ← one fictional worked example — delete when you start
```

**The rule that keeps it sane:** a deal folder changes side **at most once** in its life (at the close: `acquisition/` → `clients/` or → `lost/`). Fine-grained stage lives in `_pipeline/pipeline.md`. Folder = side, pipeline = stage. Never duplicate.

**The knot rule:** a deal is only *won* when all three are true — contract signed **and** first payment received **and** onboarding call scheduled. Two out of three is still `acquisition/`.

## What goes in a deal folder

| File | What it is |
|------|-----------|
| `00-STATUS.md` | Current state, **whose move it is**, next action + date. Always on top, always current. |
| `transcript.md` | The raw call, verbatim. Never edited. This is your evidence of what was actually said. |
| `review.md` | The honest post-call review: what you gave away, what you didn't ask, the grade. |
| `learnings.md` | Meta-patterns worth carrying to other deals (feeds `anti-patterns.md`). |
| `mail.txt` / `mail-draft.md` | What you actually sent / the annotated draft. |
| `right-side.md` | (clients only) onboarding checklist, first-impact definition, expansion routes, renewal date. |
| `01-…`, `02-…` | Numbered chronological correspondence. Highest number = newest. |

## The honest-review rules (what makes this work)

1. **Save first, always.** Transcript or mail arrives → it goes on disk before anything else. Memory is not evidence.
2. **The agent reads the transcript before your own notes.** Sellers grade their own calls a full letter too high. The agent forms its view first, then reads yours.
3. **Reviews check the anti-pattern list by name.** Not "be careful with pricing" but "anti-pattern #2 fired: you anchored on the competitor's price again, here's the line."
4. **A mistake seen twice becomes a named pattern.** The agent proposes it; you confirm; it's now checked on every future call.
5. **"Whose move is it" is sacred.** Every deal has exactly one ball-holder. If it's them — don't push. If it's you — act, today.
6. **An easy yes is a red flag, not a win.** No pushback means no commitment. The review treats friction-free deals as the riskiest ones.

## The included skills

- **`sales-coach`** — the interactive coach: prepare a call, handle "too expensive" / "send me a proposal" / "let me think about it", price an engagement on value instead of hours, structure three-option proposals. Direct, concrete, allergic to free consulting. It reads your anti-patterns and offer catalog, so the advice is about *your* selling, at *your* prices.
- **`call-review`** — paste a transcript → saved verbatim → honest review against your anti-patterns → status + pipeline updated → new patterns proposed.
- **`new-lead`** — scaffolds a dated deal folder with `00-STATUS.md` and adds the pipeline row.
- **`pipeline-review`** — the weekly sweep: stale ball-holders, leaking commitments, right-side health (is every client's first-impact on track?), and cross-deal pattern mining.

## Privacy — read this

**This template is public. Your filled copy must not be.** Transcripts contain names, prices, and other people's business details. Use the template button / `--template` flag and keep your instance **private**. Never commit API keys, invoices with personal data you don't own, or anything a client would be surprised to find on GitHub.

## Credits

The coach and review skills are original writing, but the thinking stands on shoulders. If this repo helps you, buy these — they're worth it:

- The selling philosophy draws on the **Sandler Selling System** (David Sandler, *You Can't Teach a Kid to Ride a Bike at a Seminar*) — upfront contracts, pain before product, "don't spill your candy in the lobby."
- The pricing philosophy draws on **Jonathan Stark**'s value-pricing work (*Hourly Billing Is Nuts*, the *Ditching Hourly* podcast) — price the outcome before the work, three options, the why conversation.
- The bow-tie structure draws on **Winning by Design**'s revenue architecture.

No proprietary material from any of them is included.
- Built and battle-tested on real deals by [Tim van den Bosch](https://sitelane.nl) — reviewed by the same kind of agent it ships with.

## License

[MIT](LICENSE)
