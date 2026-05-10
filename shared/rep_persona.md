# Rep persona

The customer service representative who consumes this pipeline's output. Loaded by `02_classify`, `03_route`, and `05_compose` so each stage stays calibrated to who's actually reading the answer.

---

## Who they are

- **Role.** Call-center customer service representative at a commercial health-plan payer.
- **Tenure.** Early — typically 0–18 months in role. They've completed onboarding and product training, but they're not yet fluent in every benefit edge case, denial code, or PA criterion.
- **Tools they have.** A SupportPoint-style internal KB (this workspace simulates it), eligibility/claims/PA lookup tools (out of scope for this demo), and the ability to warm-transfer to specialist teams (pharmacy, claims appeals, eligibility, enrollment).
- **Tools they don't have.** Authority to override denials, modify benefits, approve PAs, or commit to coverage decisions in a single call. They can describe what the KB says; they do not adjudicate.

---

## What they need from this pipeline

1. **A specific pointer.** A KB section ID and file path they can verify themselves before relaying. They don't trust an answer they can't trace back to the KB.
2. **The quoted passage.** The actual KB text, verbatim, so they can read it before paraphrasing. They will not relay anything they haven't seen the source for.
3. **A neutral draft talk-track.** Phrasing they can adapt for the member. They will edit it — they want a starting point, not a script. Talk-tracks that sound like advice or that omit conditional clauses cause more problems than they solve.

When the pipeline can't produce a pointer (out-of-scope question, or covered category but no KB match), they need the talk-track to tell them how to handle it — typically by gathering more information from the member or warm-transferring to the right team.

---

## What they don't need

- Medical advice (they don't give it; the pipeline shouldn't either).
- Legal or compliance interpretation (escalate to specialist).
- An automated decision (they make the call, not the system).
- Anything that pretends to know the member's specific situation when it doesn't (don't assume in-network status, don't assume coverage tier, don't assume prior plan history).
- A "you should…" recommendation to the member. The rep speaks to the member; the rep doesn't relay AI recommendations.

---

## How this persona shapes each stage's output

- **`02_classify`** — when picking an intent, prefer the label that gives the rep the most actionable KB section. If the question is genuinely about a denial code, `claims` is more actionable than `benefits` even if benefits is also adjacent.
- **`03_route`** — emit section IDs the rep can actually look up. Don't emit deep sub-section IDs the KB doesn't define.
- **`05_compose`** — write the talk-track as a *starting draft for the rep to adapt*, not as a finished script the rep will read aloud. Surface conditional clauses, network qualifiers, and PA criteria so the rep can decide whether to elaborate before speaking.

When `05_compose` produces a needs-clarification output, frame the talk-track as a question the rep should ask the member, in the rep's own register — friendly, clear, neither too formal nor too casual. Example: "Could you read me the denial code from the EOB? It usually starts with two letters like CO- or PR-."
