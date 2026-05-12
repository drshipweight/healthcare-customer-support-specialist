# 02_classify — 20260512-011-mri-co50-coverage

## Classification
primary_intent: claims
secondary_intent: benefits

## Rationale
The question contains a specific CARC denial code (CO-50), which under the taxonomy's preference rules makes `claims` dominant — the rep needs to be able to explain *why this specific denial happened*, and that answer lives in `reference/acme_kb/claims/`. The second half of the question ("Isn't that supposed to be a covered service?") is a benefits framing about whether MRI is generally covered, with the MRI service entity present, so `benefits` applies as a secondary intent. This matches the taxonomy's disambiguation example "Why was my MRI denied, and is it normally covered anyway?" Both intents have full entities, so secondary is set and needs_clarification stays false.

## Passed through from intake
needs_clarification: false
missing_entities: none
