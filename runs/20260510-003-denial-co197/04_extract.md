# 04_extract — 20260510-003-denial-co197

## Extracted passages

### Primary pointer: `CLM-1.CO-197` (file: `reference/acme_kb/claims/denial_codes.md`)
> | `CLM-1.CO-197` | CO-197 | CO (Contractual Obligation) | Precertification / prior authorization absent | The service required prior authorization, and PA was not obtained before the service. The plan denied the claim. The member's financial responsibility depends on the provider's contract — in-network providers usually absorb the loss; out-of-network providers may balance-bill. | This is the most actionable cross-cutting denial. Three things to check: (1) Did this service actually require PA? Look up `PA-IDX`. (2) If PA was required and missed, can it be retroactively requested? Check the specific policy's `PA-1.x` / `PA-2.x` review timeline. (3) The denial is appealable — see `CLM-2.1`. | `PA-IDX`, `CLM-2.1` |

### Cross-references for `CLM-1.CO-197`

- `PA-IDX` (file: `reference/acme_kb/prior_auth/pa_index.md`)
  > Master table of drugs and procedures that require prior authorization under Acme Health Plan. Use this as the first lookup when a member asks "Does X need PA?" or when a `CO-197` denial cross-references back to confirm whether PA was actually required.

  > When PA is required and obtained, the claim processes normally per the benefit grid. When PA is required and **not** obtained, the claim is denied with `CO-197` (see `CLM-1.CO-197`). Some PA-required denials can be retroactively appealed if the prescriber can demonstrate medical necessity and document the criteria; see `CLM-2.1` for the appeals process.

- `CLM-2.1` (file: `reference/acme_kb/claims/appeals_process.md`)
  > **When to file.** Within 180 days of the date on the EOB. Filing later may result in dismissal for untimeliness.

  > **What Acme does.** A reviewer who was not involved in the original denial reviews the claim and supporting documentation. For denials based on medical necessity (e.g., `CO-50`), the review is conducted by a clinical reviewer in the same or similar specialty as the service provider.

## Passed through
needs_clarification: false
missing_entities: none
