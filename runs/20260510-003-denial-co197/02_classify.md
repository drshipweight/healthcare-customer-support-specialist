# 02_classify — 20260512-003-denial-co197

## Classification
primary_intent: claims
secondary_intent: none

## Rationale
The question references a specific CARC denial code (CO-197) on an already-adjudicated claim — backward-looking, "why did this happen?" framing. The taxonomy lists "Why was my claim denied with code CO-197?" as a canonical `claims` example, and the preference rule "a specific denial code in the question → `claims` dominant" applies. No drug/CPT or cost-share entities are present to ground a secondary `prior_auth` or `benefits` label with full entities, so secondary is not set.

## Passed through from intake
needs_clarification: false
missing_entities: none
