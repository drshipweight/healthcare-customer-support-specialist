# 03_route — 20260512-007-mri-denial-co50

## Pointers

### Normal — pointers present
- `CLM-1.CO-50` (primary) — Denial code CO-50 row in the denial-codes table; the canonical answer for the "why was it denied?" half of the question. This row's `cross_references` column points to `CLM-2.1` (internal appeal); `04_extract` will pull that automatically.
- `BEN-1.7` (secondary) — Advanced imaging (MRI / CT / PET) row in the benefit grid; answers the "isn't that supposed to be a covered service?" half. The benefit grid does list MRI as covered, with PA required for non-emergent imaging — directly relevant context for a medical-necessity denial.

## Passed through
needs_clarification: false
missing_entities: none
