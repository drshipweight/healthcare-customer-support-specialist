# 04_extract — 20260510-004-ozempic-pa

## Extracted passages

### Primary pointer: `PA-IDX` (file: `reference/acme_kb/prior_auth/pa_index.md`)
> | Ozempic (semaglutide) | HCPCS — varies by prescription | Yes | `PA-1.0` | `prior_auth/policies/ozempic.md` | Glucagon-like peptide-1 (GLP-1) agonist. Covers Type 2 diabetes indication; weight-management indication requires separate review (not configured in this demo KB). Dependent coverage follows the same criteria as for the primary member — the PA is submitted under the patient receiving the drug, not the policyholder. |

### Additional pointer: `PA-1.0` (file: `reference/acme_kb/prior_auth/policies/ozempic.md`)
> **Drug.** Ozempic (semaglutide), GLP-1 receptor agonist.
> **Covered indication.** Type 2 diabetes mellitus (T2DM) glycemic control.
> **Not covered without separate review.** Weight management (semaglutide for weight management is marketed as Wegovy; PA criteria differ and are not configured in this demo KB).
> **Review timeline.** Standard 5 business days; expedited 72 hours.

> Acme Health Plan requires prior authorization for Ozempic. The criteria below apply to the patient receiving the drug, whether the patient is the primary member or a covered dependent.

(Brief: criteria summarized at `PA-1.2` diagnostic requirements and `PA-1.3` step therapy.)

## Passed through
needs_clarification: false
missing_entities: none
