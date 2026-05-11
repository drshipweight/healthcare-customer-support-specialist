# Intent taxonomy

The `02_classify` stage assigns each question exactly one `primary_intent` from the four labels below. Definitions, example questions, and the KB sub-tree each label routes into.

---

## `benefits`

**Definition.** The question is about what the member's plan covers, what they pay for a covered service, or how cost-sharing works in general. Includes "is X covered?", copay/coinsurance/deductible questions, in-network vs. out-of-network differences, and definitions of cost-share terms.

**Example questions:**
- "Is my MRI covered?"
- "What's the copay for seeing a specialist?"
- "Does my plan cover physical therapy?"
- "What does coinsurance mean?"
- "What's my deductible this year?"

**Routes to.** `reference/acme_kb/benefits/` (benefit grid + cost-sharing terms).

---

## `claims`

**Definition.** The question is about a specific claim that's already been adjudicated — typically a denial. Includes denial reason codes (CARC/RARC), why an EOB shows a particular charge, and the appeals process. Distinct from `benefits` (which is forward-looking — "what will I pay?"); claims is backward-looking — "why did this happen?"

**Example questions:**
- "Why was my claim denied with code CO-197?"
- "What does denial code PR-1 mean?"
- "Can I appeal a denial?"
- "Why is the EOB showing more than my copay?"

**Routes to.** `reference/acme_kb/claims/` (denial code table + appeals process).

---

## `prior_auth`

**Definition.** The question is about whether a specific drug or procedure requires prior authorization, what criteria apply, or how the PA process works. Keyed by drug name or CPT/HCPCS code.

**Example questions:**
- "Does Ozempic need prior auth?"
- "Is PA required for an MRI of the spine?"
- "How long does PA review take?"
- "What does the prescriber need to submit for PA?"

**Routes to.** `reference/acme_kb/prior_auth/` (PA index + per-drug/per-procedure policies).

---

## `out_of_scope`

**Definition.** The question is *outside* the three configured categories. Common out-of-scope topics in real CS work: eligibility (adding dependents, enrollment dates), billing (premiums, autopay, grace periods), network/provider directory ("is Dr. X in-network?"), pharmacy/formulary (drug tier, alternatives), ID cards. None of these are wrong questions — they're just not what this demo covers.

**Example questions:**
- "Can I add my dependent?" → eligibility, out of scope.
- "When is my premium due?" → billing, out of scope.
- "Is Dr. Smith in my network?" → network/provider, out of scope.
- "Is Lipitor on my formulary?" → pharmacy, out of scope (though closely adjacent to `prior_auth`).

**Routes to.** Nowhere. `03_route` returns empty pointers; `05_compose` produces the out-of-scope branch (acknowledge gap + suggest warm transfer).

---

## Two distinct "gap" cases — important distinction

There are two ways a question can fail to produce a KB pointer, and they are NOT the same:

1. **`out_of_scope`** — the question is outside the three configured categories entirely. Caught at `02_classify`. Compose response: "this question is outside what the demo covers; suggest a transfer to the [eligibility/billing/network/pharmacy] team."

2. **Entity-missing within a valid category** — the question's intent IS one of the three covered categories, but `01_intake` couldn't extract the entities needed to answer it (e.g., "I got a bill for my MRI" — clearly a claims question, but no denial code, no claim ID, no date). This is NOT an `out_of_scope` case. `01_intake` sets `needs_clarification: true` and lists the missing entities. Classify still emits its best-guess `primary_intent` (so the talk-track can name the right shelf). The chain short-circuits at `05_compose`, which produces a clarification output asking the rep to get the missing info from the member.

Use `out_of_scope` only when the category itself is wrong. Use `needs_clarification` when the category is right but the question is too vague to act on.

---

## Disambiguation rules (`primary_intent` vs. `secondary_intent`)

When two labels both seem to apply with **full entities present**, set `secondary_intent`. This is rare — most questions are dominantly one category.

- "Why was my MRI denied, and is it normally covered anyway?" — `primary: claims`, `secondary: benefits`. The member is asking both "why this denial?" and "is this kind of service usually covered?"
- "Does Ozempic require PA, and what would I pay if it's approved?" — `primary: prior_auth`, `secondary: benefits`. The member is asking both "is PA required?" and "what's my cost-share?"

When entities are missing (the question is too vague to fully ground either intent), do NOT set `secondary_intent` — set `needs_clarification` at intake instead. Two labels with missing entities is not multi-intent; it's underspecified intent.

**Preference rules when one label dominates:**
- A specific denial code in the question → `claims` dominant.
- A specific drug name or CPT code paired with "PA" or "prior auth" → `prior_auth` dominant.
- A "what's my copay/coinsurance/deductible" framing without a denial reference → `benefits` dominant.
