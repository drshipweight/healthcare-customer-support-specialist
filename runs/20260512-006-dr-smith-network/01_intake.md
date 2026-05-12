# 01_intake — 20260512-006-dr-smith-network

## Cleaned question
Is Dr. Smith in my network?

## Context (if provided)
none

## Entities
- drug: none
- service: none
- cpt_hcpcs: none
- denial_code: none
- dates: none
- member_relationship: none
- cost_share_terms_mentioned: none

## What the rep wants to know
Whether a specific provider ("Dr. Smith") is in the Acme Health Plan network. This is a provider-directory lookup; no recognized glossary entities are present (no drug, no service, no code, no cost-share term). The provider's name *is* the question, but provider identity is not an entity type this pipeline extracts.

## Needs clarification
needs_clarification: false
missing_entities: none

The question is well-formed and unambiguous on its own terms — the rep knows exactly what was asked. It's just outside the three covered categories. Per the contract: do not set `needs_clarification: true` for questions that are outside the covered intents; that case is handled at `02_classify` as `out_of_scope`.
