# 02_classify — 20260512-011-mri-covered

## Classification
primary_intent: benefits
secondary_intent: none

## Rationale
The question "Is MRI covered?" matches the `benefits` definition exactly — it asks whether the plan covers a specific service, and "Is my MRI covered?" is the first example in the taxonomy for this label. There is no denial code (rules out `claims`) and no prior-authorization framing (rules out `prior_auth`). Secondary intent is not set because no second category has the entities needed to anchor a parallel pointer.

## Passed through from intake
needs_clarification: false
missing_entities: none
