# 04_extract — 20260512-003-denial-co197

## Extracted passages

### Primary pointer: `CLM-1.CO-197` (file: `reference/acme_kb/claims/denial_codes.md`)
> | `CLM-1.CO-197` | CO-197 | CO | Precertification / prior authorization absent | The service required prior authorization, and PA was not obtained before the service. The plan denied the claim. The member's financial responsibility depends on the provider's contract — in-network providers usually absorb the loss; out-of-network providers may balance-bill. | This is the most actionable cross-cutting denial. Three things to check: (1) Did this service actually require PA? Look up `PA-IDX`. (2) If PA was required and missed, can it be retroactively requested? Check the specific policy's `PA-1.x` / `PA-2.x` review timeline. (3) The denial is appealable — see `CLM-2.1`. | `PA-IDX`, `CLM-2.1` |

Table header for column context:

> | Section ID | Code | Adjustment group | Name | Plain-English explanation | What the rep should do next | Cross-references |

### Cross-references for `CLM-1.CO-197`

- `PA-IDX` (file: `reference/acme_kb/prior_auth/pa_index.md`)
  > Master table of drugs and procedures that require prior authorization under Acme Health Plan. Use this as the first lookup when a member asks "Does X need PA?" or when a `CO-197` denial cross-references back to confirm whether PA was actually required.

  > When PA is required and obtained, the claim processes normally per the benefit grid. When PA is required and **not** obtained, the claim is denied with `CO-197` (see `CLM-1.CO-197`). Some PA-required denials can be retroactively appealed if the prescriber can demonstrate medical necessity and document the criteria; see `CLM-2.1` for the appeals process.

  > When PA is **not** required and the claim is denied as `CO-197` anyway, that's typically a billing error and is appealable.

- `CLM-2.1` (file: `reference/acme_kb/claims/appeals_process.md`)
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
