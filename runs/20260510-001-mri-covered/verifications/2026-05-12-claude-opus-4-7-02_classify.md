# 02_classify — 20260512-001-mri-covered (verification re-run)

## Classification
primary_intent: benefits
secondary_intent: none

## Rationale
The intake's cleaned question — "Is my MRI covered?" — is one of the canonical `benefits` example questions in the taxonomy, and the rep-want restatement frames the ask as coverage and cost-share for the MRI service. The taxonomy's preference rule for cost-share framing absent any denial reference points to `benefits`; the question carries no denial code (so `claims` is excluded), no drug name or CPT paired with PA language (so `prior_auth` is excluded), and is squarely inside the three covered categories (so `out_of_scope` is excluded). No second label applies with full entities present, so `secondary_intent` is not set.

## Passed through from intake
needs_clarification: false
missing_entities: none
