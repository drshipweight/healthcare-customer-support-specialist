# 04_extract — 20260512-006-dr-smith-network

## Empty extract
empty_reason: out_of_scope
rationale_from_route: The question is a network / provider-directory lookup ("is Dr. X in-network?"). This pipeline covers benefits, claims, and prior authorization for Acme Health Plan — not the provider directory. Suggested handling: warm-transfer to the network / provider team, or direct the member to the online provider-finder tool if available.

## Passed through
needs_clarification: false
missing_entities: none

(No KB files were opened — there's nothing to extract from an empty pointer list. This is a defined, valid output of the extract stage; compose handles it via the out-of-scope branch.)
