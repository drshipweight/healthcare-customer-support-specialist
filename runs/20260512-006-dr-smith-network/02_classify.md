# 02_classify — 20260512-006-dr-smith-network

## Classification
primary_intent: out_of_scope
secondary_intent: none

## Rationale
"Is Dr. X in my network?" is the canonical network / provider-directory question — one of the named out-of-scope categories in `shared/intent_taxonomy.md`. No denial code, no drug, no service, no cost-share framing maps to `claims`, `prior_auth`, or `benefits`. The taxonomy explicitly lists "Is Dr. Smith in my network?" as an out-of-scope example.

`out_of_scope` is correct here rather than `needs_clarification` because the *category itself* isn't covered, not because entities are missing within a covered category. Per the taxonomy's two-gap distinction: "Use `out_of_scope` only when the category itself is wrong."

## Passed through from intake
needs_clarification: false
missing_entities: none
