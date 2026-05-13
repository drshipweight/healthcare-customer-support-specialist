# 04_extract — 20260512-004-ozempic-pa

## Extracted passages

### Primary pointer: `PA-IDX` (file: `reference/acme_kb/prior_auth/pa_index.md`)
> | Ozempic (semaglutide) | HCPCS — varies by prescription | Yes | `PA-1.0` | `prior_auth/policies/ozempic.md` | Glucagon-like peptide-1 (GLP-1) agonist. Covers Type 2 diabetes indication; weight-management indication requires separate review (not configured in this demo KB). Dependent coverage follows the same criteria as for the primary member — the PA is submitted under the patient receiving the drug, not the policyholder. |

Table header for column context:

> | Drug / Procedure | CPT / HCPCS code | PA required? | Policy section ID | Policy file | Notes |

Index note relevant to the dependent reference:

> **PA submitted under the dependent who's receiving care.** When a member asks "does my husband need PA for X?", the answer is the same as for the member — the criteria attach to the patient, not the policyholder. The talk-track should not require an eligibility check (eligibility is outside what this demo covers).

### Secondary pointer: `PA-1.0` (file: `reference/acme_kb/prior_auth/policies/ozempic.md`)
> **Drug.** Ozempic (semaglutide), GLP-1 receptor agonist.
> **Covered indication.** Type 2 diabetes mellitus (T2DM) glycemic control.
> **Not covered without separate review.** Weight management (semaglutide for weight management is marketed as Wegovy; PA criteria differ and are not configured in this demo KB).
> **Review timeline.** Standard 5 business days; expedited 72 hours.
>
> Acme Health Plan requires prior authorization for Ozempic. The criteria below apply to the patient receiving the drug, whether the patient is the primary member or a covered dependent.

Criteria the prescriber will need to document (from `PA-1.2` and `PA-1.3`, same file):

> Prior authorization requests must include documentation of:
>
> 1. **Confirmed Type 2 diabetes diagnosis**, supported by either:
>    - HbA1c ≥ 6.5% on two separate occasions, OR
>    - Fasting plasma glucose ≥ 126 mg/dL on two separate occasions, OR
>    - Random plasma glucose ≥ 200 mg/dL with classic hyperglycemia symptoms.
> 2. **Current HbA1c value** within the last 90 days.
> 3. **Patient age ≥ 18** at the time of prescription.

> Before Ozempic is approved, the patient must have had a documented trial of, OR a documented contraindication to:
>
> 1. **Metformin** (or metformin-containing combination) at a therapeutic dose for ≥ 3 months, AND
> 2. **At least one additional non-GLP-1 oral antidiabetic** (e.g., sulfonylurea, SGLT2 inhibitor, DPP-4 inhibitor) for ≥ 3 months.

## Passed through
needs_clarification: false
missing_entities: none
