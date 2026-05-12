# 05_compose — 20260512-011-mri-co50-coverage

## Where to look
- `CLM-1.CO-50` — reference/acme_kb/claims/denial_codes.md
- `BEN-1.7` — reference/acme_kb/benefits/benefit_grid.md
- `CLM-2.1` (cross-reference) — reference/acme_kb/claims/appeals_process.md

## What it says

> | `CLM-1.CO-50` | CO-50 | CO | Not deemed medically necessary | The plan determined the service was not medically necessary as billed. The claim was denied; the member may be billed by the provider unless they had an in-network advance notice of non-coverage. | This denial is often appealable with additional clinical documentation. Offer to start an appeal or warm-transfer to the appeals team. | `CLM-2.1` (internal appeal) |

> All copay and coinsurance values below apply *after* the annual deductible has been met, unless the row notes otherwise (e.g., preventive care, which is covered 100% from the first dollar).
>
> | `BEN-1.7` | Advanced imaging (MRI / CT / PET) | $300 copay | 40% coinsurance | PA required for non-emergent — see `PA-IDX` (entries `PA-2.x` for spine MRI) |

> For denials based on medical necessity (e.g., `CO-50`), the review [in an internal appeal] is conducted by a clinical reviewer in the same or similar specialty as the service provider.

## Suggested phrasing

According to your plan's benefit grid, advanced imaging like MRI is a covered service — the in-network share is a $300 copay after the deductible is met, and out-of-network is 40% coinsurance after the deductible (I can confirm which one applied to this claim if that would help). The CO-50 code on this specific claim means the plan determined the service wasn't medically necessary as billed, which is a different question from whether the service is covered in general. Per the appeals policy, this type of denial is often appealable with additional clinical documentation from the provider, and the review is done by a clinical reviewer in the same specialty as the provider who ordered the MRI. I can start an internal appeal request with you, or transfer you to the appeals team — whichever you'd prefer.

**You may also want to check:** `CLM-2.1` (`reference/acme_kb/claims/appeals_process.md`) for the full internal-appeal procedure — who can file, the 180-day filing window from the EOB date, what to include in the written request, and Acme's 60-day standard decision timeline (72 hours for expedited).
