# 02_classify — 20260512-010-mri-co50-coverage

## Classification
primary_intent: claims
secondary_intent: benefits

## Rationale
The question contains a specific denial code (CO-50) on an adjudicated claim, which the taxonomy's preference rule dominates as `claims`. The member also asks "isn't that supposed to be a covered service?" — a benefits-framed sub-question about whether MRI is a covered benefit generally. Both entities are present (MRI + CO-50) and `needs_clarification` is false, so per the taxonomy's example ("Why was my MRI denied, and is it normally covered anyway?"), `secondary_intent: benefits` is appropriate. `claims` is primary because it is the more actionable shelf for a rep holding an EOB with a CARC.

## Passed through from intake
needs_clarification: false
missing_entities: none
