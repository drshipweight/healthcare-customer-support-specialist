# 02_classify — 20260510-003-denial-co197

## Classification
primary_intent: claims
secondary_intent: none

## Rationale
The question is backward-looking about a specific denial code (CO-197) on an EOB. The taxonomy's preference rule applies: a specific denial code in the question makes `claims` dominant. No secondary intent is set — although CO-197 is cross-cutting (touches PA and appeals), those are surfaced via the KB's `cross_references` column on the `CLM-1.CO-197` row, not via a separate intent.

## Passed through from intake
needs_clarification: false
missing_entities: none
