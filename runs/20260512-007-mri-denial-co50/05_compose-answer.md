# 05_compose — 20260512-007-mri-denial-co50

## Where to look
- `CLM-1.CO-50` (primary) — `reference/acme_kb/claims/denial_codes.md` (CO-50 row, medical-necessity denial)
- `BEN-1.7` (secondary) — `reference/acme_kb/benefits/benefit_grid.md` (Advanced imaging row)
- `CLM-2.1` (cross-reference) — `reference/acme_kb/claims/appeals_process.md`

## What it says
> | `CLM-1.CO-50` | CO-50 | CO | Not deemed medically necessary | The plan determined the service was not medically necessary as billed. The claim was denied; the member may be billed by the provider unless they had an in-network advance notice of non-coverage. | This denial is often appealable with additional clinical documentation. Offer to start an appeal or warm-transfer to the appeals team. | `CLM-2.1` (internal appeal) |

> | `BEN-1.7` | Advanced imaging (MRI / CT / PET) | $300 copay | 40% coinsurance | PA required for non-emergent — see `PA-IDX` (entries `PA-2.x` for spine MRI) |

> All copay and coinsurance values below apply *after* the annual deductible has been met, unless the row notes otherwise.

## Suggested phrasing
MRI is a covered service under your plan — in-network it's a $300 copay after the deductible is met; out-of-network is 40% coinsurance after the deductible, which is materially different. The denial code on this specific claim is CO-50, which means the plan determined this MRI wasn't medically necessary as billed; that's a clinical judgment about this specific service, not a statement that MRI is uncovered in general. CO-50 denials are commonly appealable with additional clinical documentation from the prescriber.

**You may also want to check:**
- `CLM-2.1` (`reference/acme_kb/claims/appeals_process.md`) — appeals must be filed within 180 days of the EOB date, and medical-necessity denials are reviewed by a clinical reviewer in the same specialty as the service provider.
