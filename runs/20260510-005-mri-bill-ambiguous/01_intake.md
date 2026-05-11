# 01_intake — 20260510-005-mri-bill-ambiguous

## Cleaned question
I got a bill for an MRI that I thought was covered.

## Context (if provided)
none

## Entities
- drug: none
- service: MRI (advanced imaging)
- cpt_hcpcs: none
- denial_code: none (the member mentions a bill but doesn't quote a code)
- dates: none
- member_relationship: none
- cost_share_terms_mentioned: none

## What the rep wants to know
Why the member received a bill for an MRI they expected to be covered. Multiple plausible explanations: a denied claim (claims question), a cost-share that applied as designed like deductible/coinsurance (benefits question), or PA wasn't obtained (PA + claims). Without more information, none can be confirmed.

## Needs clarification
needs_clarification: true
missing_entities: [denial_code_or_remark_code, claim_id_or_eob_date, network_status_of_imaging_facility]

The question is recognizably about a specific bill, but the rep needs the denial/remark code from the EOB (if any), the date or claim ID, and ideally the network status of the imaging facility before any KB lookup can produce a substantively correct answer. The pipeline should short-circuit to compose's clarification branch rather than guessing.
