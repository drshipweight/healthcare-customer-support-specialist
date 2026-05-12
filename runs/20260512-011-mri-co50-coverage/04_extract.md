# 04_extract — 20260512-011-mri-co50-coverage

## Extracted passages

### Primary pointer: `CLM-1.CO-50` (file: `reference/acme_kb/claims/denial_codes.md`)

> | Section ID | Code | Adjustment group | Name | Plain-English explanation | What the rep should do next | Cross-references |
> |---|---|---|---|---|---|---|
> | `CLM-1.CO-50` | CO-50 | CO | Not deemed medically necessary | The plan determined the service was not medically necessary as billed. The claim was denied; the member may be billed by the provider unless they had an in-network advance notice of non-coverage. | This denial is often appealable with additional clinical documentation. Offer to start an appeal or warm-transfer to the appeals team. | `CLM-2.1` (internal appeal) |

> **The adjustment group prefix changes who owes what.** `CO` = the provider absorbs the charge (usually). `PR` = the member is responsible. `OA` = another payer or non-coverage issue. Confusing CO and PR amounts on an EOB is one of the most common member complaints.

### Secondary pointer: `BEN-1.7` (file: `reference/acme_kb/benefits/benefit_grid.md`)

> All copay and coinsurance values below apply *after* the annual deductible has been met, unless the row notes otherwise (e.g., preventive care, which is covered 100% from the first dollar).

> | Section ID | Service | In-network member cost (after deductible) | Out-of-network member cost (after deductible) | PA notes |
> |---|---|---|---|---|
> | `BEN-1.7` | Advanced imaging (MRI / CT / PET) | $300 copay | 40% coinsurance | PA required for non-emergent — see `PA-IDX` (entries `PA-2.x` for spine MRI) |

### Cross-references for `CLM-1.CO-50`
- `CLM-2.1` (file: `reference/acme_kb/claims/appeals_process.md`)
  > ## `CLM-2.1` — Internal appeal (first-level)
  >
  > **Who can file.** The member, or anyone the member authorizes in writing (typically a family member, provider, or designated representative).
  >
  > **When to file.** Within 180 days of the date on the EOB. Filing later may result in dismissal for untimeliness.
  >
  > **How to file.**
  > 1. Submit a written appeal request, either by mail or through the member portal. The request should include: member name and ID, claim number, the date of service, the denial code from the EOB, and a brief description of why the member believes the denial is incorrect.
  > 2. Attach any supporting documentation: letters from the provider explaining medical necessity, records of prior authorization attempts, or other evidence that addresses the denial reason.
  > 3. Acme acknowledges receipt within 5 business days.
  >
  > **What Acme does.** A reviewer who was not involved in the original denial reviews the claim and supporting documentation. For denials based on medical necessity (e.g., `CO-50`), the review is conducted by a clinical reviewer in the same or similar specialty as the service provider.
  >
  > **Decision.** Acme issues a written decision overturning, partially overturning, or upholding the denial. If upheld, the decision letter includes information about the member's right to request external review.

## Passed through
needs_clarification: false
missing_entities: none
