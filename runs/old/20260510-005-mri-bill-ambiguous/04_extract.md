# 04_extract — 20260510-005-mri-bill-ambiguous

## Empty extract
empty_reason: no_kb_match
rationale_from_route: Best-guess primary intent is `claims`, but with `needs_clarification: true` and no denial code, remark code, claim ID, or date to anchor a specific lookup, no concrete pointer was emitted. Compose will produce the clarification branch.

## Passed through
needs_clarification: true
missing_entities: [denial_code_or_remark_code, claim_id_or_eob_date, network_status_of_imaging_facility]

(No KB files were opened — there's nothing to extract from an empty pointer list. This is a defined, valid output of the extract stage; compose handles it.)
