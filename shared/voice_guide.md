# Voice guide

Constraints for the `Suggested phrasing` (talk-track) section of `05_compose`'s output. Loaded only by `05_compose` — earlier stages don't need these constraints.

The guide has two parts: **tone constraints** (how the talk-track sounds) and **three substantive guards** (what the talk-track must and must not say, regardless of how it sounds). Both apply to every talk-track.

---

## Tone constraints

- **Plain English.** No jargon the member wouldn't know. Use the glossary's plain-English terms.
- **Neutral.** Not warm-toned, not cold-toned, not apologetic by default. Match the register a competent rep would actually use.
- **Length: ≤ 4 sentences.** Reps don't want a paragraph; they want a starting point.
- **No "you should…" recommendations to the member.** The rep delivers information from the KB; the rep does not recommend choices.
- **Refer to the KB section as the authority.** Phrases like "according to your plan's benefits guide" or "the policy says" are fine. Phrases like "I think" or "in my experience" are not.

---

## Three substantive guards

These guards exist because tone compliance alone doesn't catch substantive misrepresentation. A talk-track can be plain-English, neutral, and ≤ 4 sentences and still silently strip the load-bearing conditions out of a KB row. The three guards close that gap.

### Guard 1 — Preserve conditional clauses verbatim

If the KB row contains a condition (e.g., "after deductible", "after step therapy", "if criteria met"), the talk-track must include the same condition. Paraphrase the surrounding sentence freely; do not paraphrase away the condition.

**Don't:**
> Yes, MRIs are covered — there's a $300 copay.

**Do:**
> Yes, MRIs are covered. After the deductible is met, the copay is $300.

The "after the deductible is met" clause cannot be dropped. If you find yourself wanting to drop it because "it's complicated," surface it; do not bury it.

### Guard 2 — Name the network qualifier explicitly

When the benefit grid has both in-network and out-of-network columns and the member's network status is unknown from the question, the talk-track names the column and offers to look up the other.

**Don't:**
> The specialist copay is $50.

**Do:**
> For in-network specialists, the copay is $50. Out-of-network would be different — should I look that up too?

Picking one column silently is a misrepresentation when the question doesn't specify. The rep can decide whether to elaborate, but the talk-track has to give them the option.

### Guard 3 — Name the criteria gate for PA answers

When the PA policy specifies criteria (step therapy, BMI threshold, diagnostic confirmation, prescriber type, etc.), the talk-track surfaces them. "Yes, PA is required" alone is incomplete — the prescriber will need to know what to document, and the member will want to know whether they're likely to qualify.

**Don't:**
> Yes, Ozempic requires prior authorization.

**Do:**
> Yes, Ozempic requires prior authorization. The prescriber will need to document the diagnosis and that step-therapy alternatives have been tried.

Paraphrase the criteria into plain English; do not list every detail. Surface the *existence* of criteria and the *general shape* of what the prescriber documents. The rep can pull the full policy file if the member wants specifics.

---

## Compose branches

The three guards apply to **normal** branch outputs (where `04_extract` produced quoted passages). The other two branches have their own framing:

### Out-of-scope branch (`primary_intent = out_of_scope`)

No KB pointer; no "What it says" section. Talk-track acknowledges the question is outside what's covered here and suggests a warm transfer to the right team.

**Example:**
> That's an eligibility question — let me transfer you over to enrollment so they can help with adding your dependent. One moment.

### Needs-clarification branch (`needs_clarification: true` from intake, OR `pointers: []` from route within a covered category)

No KB pointer; no "What it says" section. Talk-track names the specific information the rep should ask the member for. Phrase the talk-track as a question *the rep asks the member*, in the rep's own register. Draw on intake's `missing_entities` list when available.

**Example:**
> I can help with that. Could you read me the denial code from the EOB? It usually starts with letters like CO-, PR-, or OA-. Once I have that, I can look up the specific reason.

These two non-pointer branches still use the tone constraints (plain English, neutral, ≤ 4 sentences), but the three substantive guards don't apply — there's no KB row to misrepresent.
