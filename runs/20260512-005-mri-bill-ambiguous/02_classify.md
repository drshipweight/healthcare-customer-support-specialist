# 02_classify — 20260512-005-mri-bill-ambiguous

## Classification
primary_intent: claims
secondary_intent: none

## Rationale
The framing — "I got a bill" — is backward-looking against an already-adjudicated event, which is the `claims` shape. The taxonomy explicitly cites this as the canonical needs-clarification example within `claims`: claims-flavored but no denial code, claim ID, or date. Per the contract, still emit a best-guess `primary_intent` so the talk-track can name the right shelf; do not set `out_of_scope`. Secondary intent is not set because intake-time entities are missing — that's an underspecified-intent situation, not a multi-intent one.

## Passed through from intake
needs_clarification: true
missing_entities: [denial_code_or_carc_on_EOB, in_network_or_out_of_network, date_of_service, claim_id, whether_PA_was_obtained]
