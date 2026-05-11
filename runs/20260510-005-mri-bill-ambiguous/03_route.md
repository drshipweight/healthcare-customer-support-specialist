# 03_route — 20260510-005-mri-bill-ambiguous

## Pointers
pointers: []

(Best-guess primary intent is `claims`, but with `needs_clarification: true` and no denial code, remark code, claim ID, or date to anchor a specific lookup, no concrete pointer is emitted. The chain will short-circuit at `05_compose` to the clarification branch. The talk-track will reference the claims domain — the EOB and the denial-code table — as the shelf the rep would look on once the missing info is gathered.)

## Passed through
needs_clarification: true
missing_entities: [denial_code_or_remark_code, claim_id_or_eob_date, network_status_of_imaging_facility]
