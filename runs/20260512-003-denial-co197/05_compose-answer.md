# 05_compose — 20260512-003-denial-co197

## Where to look
- `CLM-1.CO-197` — reference/acme_kb/claims/denial_codes.md
- `PA-IDX` — reference/acme_kb/prior_auth/pa_index.md (cross-reference)
- `CLM-2.1` — reference/acme_kb/claims/appeals_process.md (cross-reference)

## What it says
> | `CLM-1.CO-197` | CO-197 | CO | Precertification / prior authorization absent | The service required prior authorization, and PA was not obtained before the service. The plan denied the claim. The member's financial responsibility depends on the provider's contract — in-network providers usually absorb the loss; out-of-network providers may balance-bill. | … (1) Did this service actually require PA? Look up `PA-IDX`. (2) If PA was required and missed, can it be retroactively requested? Check the specific policy's `PA-1.x` / `PA-2.x` review timeline. (3) The denial is appealable — see `CLM-2.1`. | `PA-IDX`, `CLM-2.1` |

## Suggested phrasing
CO-197 means the service required prior authorization and PA was not obtained before the service was performed, so the claim was denied. What the member owes depends on the provider's contract — an in-network provider usually absorbs the loss, while an out-of-network provider may balance-bill. Before going further, the policy says to confirm two things: whether the service actually required PA (looked up in the PA index), and whether the prescriber can retroactively request it under the specific policy's review timeline. If PA was required and missed, the denial is appealable — internal appeals must be filed within 180 days of the EOB date.

**You may also want to check:** `PA-IDX` (PA index — confirms whether PA was actually required for the specific drug or procedure on the claim) and `CLM-2.1` (internal appeal process, including the 180-day filing window and the documentation the prescriber should attach).
