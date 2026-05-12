# 02_classify — 20260512-007-mri-denial-co50

## Classification
primary_intent: claims
secondary_intent: benefits

## Rationale
The denial code (`CO-50`) is the most specific anchor in the question and dominates by the taxonomy's preference rule: "A specific denial code in the question → `claims` dominant." That sets `primary_intent: claims`.

`secondary_intent: benefits` is appropriate because the second half of the question ("isn't that supposed to be a covered service?") is a distinct forward-looking coverage question, not a restatement of the denial question. Both labels apply with full entities present (denial code AND service named) — which is the exact condition the taxonomy's disambiguation rules require for a secondary intent. The taxonomy lists "Why was my MRI denied, and is it normally covered anyway?" as a canonical example of this dual-intent pattern; this run is that pattern in the wild.

## Passed through from intake
needs_clarification: false
missing_entities: none
