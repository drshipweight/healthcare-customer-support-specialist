# `PA-IDX` — Prior Authorization index

Master table of drugs and procedures that require prior authorization under Acme Health Plan. Use this as the first lookup when a member asks "Does X need PA?" or when a `CO-197` denial cross-references back to confirm whether PA was actually required.

Each row points to the specific policy file with the criteria, prescriber requirements, and review timeline.

| Drug / Procedure | CPT / HCPCS code | PA required? | Policy section ID | Policy file | Notes |
|---|---|---|---|---|---|
| Ozempic (semaglutide) | HCPCS — varies by prescription | Yes | `PA-1.0` | `prior_auth/policies/ozempic.md` | Glucagon-like peptide-1 (GLP-1) agonist. Covers Type 2 diabetes indication; weight-management indication requires separate review (not configured in this demo KB). Dependent coverage follows the same criteria as for the primary member — the PA is submitted under the patient receiving the drug, not the policyholder. |
| MRI of lumbar spine without contrast | CPT 72148 | Yes | `PA-2.0` | `prior_auth/policies/mri_spine.md` | Most non-emergent advanced imaging requires PA under the benefit grid (`BEN-1.7`). Spine MRI specifically requires documentation of prior conservative care (see `PA-2.2`). |

---

## Notes for the rep

- **PA is keyed by drug name or CPT/HCPCS code.** If the member doesn't know the code, the drug or procedure name is enough to look up here; the policy file has the criteria.
- **PA submitted under the dependent who's receiving care.** When a member asks "does my husband need PA for X?", the answer is the same as for the member — the criteria attach to the patient, not the policyholder. The talk-track should not require an eligibility check (eligibility is outside what this demo covers).
- **Demo KB intentionally narrow.** This demo workspace covers only Ozempic and lumbar-spine MRI as worked PA examples. Real Acme would have many more entries. If a member's question is about a drug or procedure not listed here, treat it as a `needs_clarification` case (ask for the specific name) rather than `out_of_scope` — PA-required-or-not is genuinely a `prior_auth` question; we just don't have the policy for this demo.

---

## How PA interacts with claims

When PA is required and obtained, the claim processes normally per the benefit grid. When PA is required and **not** obtained, the claim is denied with `CO-197` (see `CLM-1.CO-197`). Some PA-required denials can be retroactively appealed if the prescriber can demonstrate medical necessity and document the criteria; see `CLM-2.1` for the appeals process.

When PA is **not** required and the claim is denied as `CO-197` anyway, that's typically a billing error and is appealable.
