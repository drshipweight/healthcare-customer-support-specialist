# 04_extract — 20260512-009-mri-covered

## Extracted passages

### Primary pointer: `BEN-1.7` (file: `reference/acme_kb/benefits/benefit_grid.md`)

> **Annual deductible.** Individual: $1,500 in-network / $3,000 out-of-network. Family: 2× individual.
>
> All copay and coinsurance values below apply *after* the annual deductible has been met, unless the row notes otherwise (e.g., preventive care, which is covered 100% from the first dollar).
>
> When a service requires prior authorization, the row's **PA notes** column points to `PA-IDX` (the PA index) for the specific policy.
>
> | Section ID | Service | In-network member cost (after deductible) | Out-of-network member cost (after deductible) | PA notes |
> |---|---|---|---|---|
> | `BEN-1.7` | Advanced imaging (MRI / CT / PET) | $300 copay | 40% coinsurance | PA required for non-emergent — see `PA-IDX` (entries `PA-2.x` for spine MRI) |
>
> - **Advanced imaging needs PA.** Routes to `PA-IDX` for the lookup. Spine MRI specifically lives at `PA-2.x`.

## Passed through
needs_clarification: false
missing_entities: none
