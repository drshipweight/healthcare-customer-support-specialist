# 03_route — 20260512-005-mri-bill-ambiguous

## Pointers

### Empty — no KB match within valid category
pointers: []
empty_reason: no_kb_match
rationale: Primary intent is `claims`, but the question carries no denial code, claim ID, or date — the load-bearing entities needed to anchor a `CLM-1.<code>` row. Searched the `CLM-1.*` subtree and there is no specific pointer to emit without the EOB denial code. The talk-track should ask the member for the denial code (and adjacent details) so a subsequent run can route to the specific `CLM-1.<code>` row.

## Passed through
needs_clarification: true
missing_entities: [denial_code_or_carc_on_EOB, in_network_or_out_of_network, date_of_service, claim_id, whether_PA_was_obtained]
