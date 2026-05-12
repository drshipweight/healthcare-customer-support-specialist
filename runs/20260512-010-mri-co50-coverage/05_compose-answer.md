# 05_compose — 20260512-010-mri-co50-coverage

## Where to look
- `CLM-1.CO-50` — reference/acme_kb/claims/denial_codes.md
- `BEN-1.7` — reference/acme_kb/benefits/benefit_grid.md
- `CLM-2.1` (cross-reference from CO-50 row) — reference/acme_kb/claims/appeals_process.md

## What it says

> | `CLM-1.CO-50` | CO-50 | CO | Not deemed medically necessary | The plan determined the service was not medically necessary as billed. The claim was denied; the member may be billed by the provider unless they had an in-network advance notice of non-coverage. | This denial is often appealable with additional clinical documentation. Offer to start an appeal or warm-transfer to the appeals team. | `CLM-2.1` (internal appeal) |

> | `BEN-1.7` | Advanced imaging (MRI / CT / PET) | $300 copay | 40% coinsurance | PA required for non-emergent — see `PA-IDX` (entries `PA-2.x` for spine MRI) |
>
> All copay and coinsurance values below apply *after* the annual deductible has been met, unless the row notes otherwise.

## Suggested phrasing

MRI is a covered benefit under your plan, but a CO-50 denial is a separate determination — it means the plan decided that this particular service wasn't medically necessary as billed, so "covered service" and "this claim was paid" aren't the same question. For in-network advanced imaging, the benefit grid shows a $300 copay after the annual deductible is met, and out-of-network would be 40% coinsurance after deductible — I can confirm which column applies once I look at the claim. The policy also notes that non-emergent MRIs require prior authorization with documented clinical criteria, so it's worth checking whether PA was on file before the service. CO-50 denials are often appealable with additional clinical documentation from the prescriber, and the appeal window is 180 days from the date on the EOB — I can either walk through next steps with you or warm-transfer to the appeals team.

**You may also want to check:** The internal appeal process (`CLM-2.1`) — for medical-necessity denials like CO-50, the appeal is reviewed by a clinical reviewer in the same or similar specialty as the provider, and Acme acknowledges receipt within 5 business days. Standard internal-appeal decisions issue within 60 days (timelines at `CLM-2.3`).
