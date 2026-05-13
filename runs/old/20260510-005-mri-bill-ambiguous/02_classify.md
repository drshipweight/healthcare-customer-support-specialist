# 02_classify — 20260510-005-mri-bill-ambiguous

## Classification
primary_intent: claims
secondary_intent: none

## Rationale
The framing ("I got a bill") is backward-looking about something that already happened — the canonical shape of a `claims` question. `claims` is the best-guess primary intent so the talk-track can name the right shelf (the EOB, the denial-code table) when asking the member for clarification.

No `secondary_intent` is set. The question *could* be benefits-flavored (deductible / coinsurance applied as designed) instead of a denial, but with no entities present to distinguish, this is a `needs_clarification` case rather than a multi-intent case. Per the taxonomy: "Two labels with missing entities is not multi-intent; it's underspecified intent."

## Passed through from intake
needs_clarification: true
missing_entities: [denial_code_or_remark_code, claim_id_or_eob_date, network_status_of_imaging_facility]
