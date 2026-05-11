# 02_classify — 20260510-004-ozempic-pa

## Classification
primary_intent: prior_auth
secondary_intent: none

## Rationale
The question pairs a specific drug name (Ozempic) with the "prior auth" framing. The taxonomy's preference rule applies: drug + "PA" → `prior_auth` dominant. The member-relationship reference doesn't shift intent — PA criteria attach to the patient, not the policyholder, so the answer is the same whether the question is for the member or a covered dependent.

## Passed through from intake
needs_clarification: false
missing_entities: none
