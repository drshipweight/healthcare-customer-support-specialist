# 02_classify — 20260512-004-ozempic-pa

## Classification
primary_intent: prior_auth
secondary_intent: none

## Rationale
The question names a specific drug (Ozempic) and asks "does it need prior auth?" — the taxonomy's canonical `prior_auth` shape, and the preference rule "a specific drug name or CPT code paired with 'PA' or 'prior auth' → `prior_auth` dominant" applies. The dependent reference does not change intent (PA is keyed to the patient receiving care, and eligibility is out of scope per the rep persona's tooling). No cost-share or denial entities are present, so no secondary intent.

## Passed through from intake
needs_clarification: false
missing_entities: none
