# 01_intake — 20260512-005-mri-bill-ambiguous

## Cleaned question
I got a bill for an MRI that I thought was covered.

## Context (if provided)
none

## Entities
- drug: none
- service: MRI
- cpt_hcpcs: none
- denial_code: none
- dates: none
- member_relationship: none
- cost_share_terms_mentioned: none

## What the rep wants to know
Why the member was billed for an MRI they expected the plan to cover — could be a denial, deductible application, network-status issue, missing PA, or a billing error. Cannot be resolved without more entity detail.

## Needs clarification
needs_clarification: true
missing_entities: [denial_code_or_carc_on_EOB, in_network_or_out_of_network, date_of_service, claim_id, whether_PA_was_obtained]
