---
name: new-lead
description: >
  Scaffold a new deal folder and pipeline row. Use when the user mentions a new lead,
  prospect, inquiry, or potential deal that has no folder yet — "new lead", "someone
  reached out", "I got an inquiry from…", or when a shared artifact concerns a
  counterparty that doesn't exist in the archive.
---

# New lead

1. **Check it's actually new:** grep `acquisition/ parked/ clients/ lost/ churned/` for the name. Existing folder → update that one instead; if it is in `parked/`, move it back to `acquisition/` (rule: never create a duplicate).
2. **Create** `acquisition/YYYY-MM-DD-[short-id]/` with today's date. Short-id is readable and specific: `acme-webshop-rebuild`, not `acme`.
3. **Write `00-STATUS.md`:**
   - State: 1–2 sentences — who they are, what they want, how they arrived (referral? inbound? event?).
   - Ball with: who moves next.
   - Next action: concrete + date.
   - Last updated: today.
4. **Save the artifact** that announced the lead (mail, DM, transcript) as `01-YYYY-MM-DD-inbound.md` — verbatim.
5. **Update `_pipeline/pipeline.md`:** dated Log entry (≤5 lines) + row under Active leads.
6. **Classify the relationship:** friend / ex-student / friend-of-friend / cold? If it's one of the first three, surface the matching script from `_system/free-advice-policy.md` *now* — before the first conversation, not after the free work happened.
7. **Pre-call prep, if a call is coming:** suggest a `call-script.md` with an upfront agreement (purpose, duration, acceptable outcomes incl. "no"), the 2–3 pain questions to ask, and the anti-patterns from `_system/anti-patterns.md` most likely to fire with this type of counterparty.
