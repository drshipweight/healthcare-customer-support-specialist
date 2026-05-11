# Acme Health Plan — KB Index

**Plan type.** Acme Health Plan is a fictional **PPO commercial health plan**. All KB content below describes this fictional plan. The structure (categories, document shapes, code conventions) mirrors real public templates from CMS, the ACA SBC standard, and the Washington Publishing Company CARC/RARC code list — but no proprietary payer content is copied verbatim.

**Section ID scheme.** Every KB section has a stable identifier of the form `<CATEGORY>-<DOCTYPE>.<SUBNUM>`. This index is the **single source of truth** — `03_route` emits section IDs only; `04_extract` looks them up here to resolve to current file paths.

| ID prefix | Category | Doctype |
|---|---|---|
| `BEN-1.x` | benefits | Benefit grid rows |
| `BEN-2.x` | benefits | Cost-sharing term definitions |
| `CLM-1.<code>` | claims | Denial code rows (one ID per code, e.g., `CLM-1.CO-197`) |
| `CLM-2.x` | claims | Appeals process sections |
| `PA-IDX` | prior_auth | PA index (master table) |
| `PA-1.x` | prior_auth | Ozempic PA policy sections |
| `PA-2.x` | prior_auth | MRI-spine PA policy sections |

---

## Catalog

### Benefits (`reference/acme_kb/benefits/`)

| Section ID | Title | File |
|---|---|---|
| `BEN-1.0` | Acme Benefit Grid — overview | `benefits/benefit_grid.md` |
| `BEN-1.1` | Primary care visit | `benefits/benefit_grid.md` |
| `BEN-1.2` | Specialist visit | `benefits/benefit_grid.md` |
| `BEN-1.3` | Urgent care | `benefits/benefit_grid.md` |
| `BEN-1.4` | Emergency room | `benefits/benefit_grid.md` |
| `BEN-1.5` | Inpatient hospital admission | `benefits/benefit_grid.md` |
| `BEN-1.6` | Outpatient surgery | `benefits/benefit_grid.md` |
| `BEN-1.7` | Advanced imaging (MRI / CT / PET) | `benefits/benefit_grid.md` |
| `BEN-1.8` | Preventive care | `benefits/benefit_grid.md` |
| `BEN-1.9` | Lab work | `benefits/benefit_grid.md` |
| `BEN-1.10` | Physical therapy | `benefits/benefit_grid.md` |
| `BEN-2.0` | Cost-sharing terms — overview | `benefits/cost_sharing_terms.md` |
| `BEN-2.1` | Copay | `benefits/cost_sharing_terms.md` |
| `BEN-2.2` | Coinsurance | `benefits/cost_sharing_terms.md` |
| `BEN-2.3` | Deductible | `benefits/cost_sharing_terms.md` |
| `BEN-2.4` | Out-of-pocket maximum | `benefits/cost_sharing_terms.md` |
| `BEN-2.5` | Allowed amount | `benefits/cost_sharing_terms.md` |

### Claims (`reference/acme_kb/claims/`)

| Section ID | Title | File |
|---|---|---|
| `CLM-1.0` | Denial codes — overview & how to read the table | `claims/denial_codes.md` |
| `CLM-1.CO-45` | CO-45: Charge exceeds fee schedule | `claims/denial_codes.md` |
| `CLM-1.CO-50` | CO-50: Not deemed medically necessary | `claims/denial_codes.md` |
| `CLM-1.CO-97` | CO-97: Benefit included in another procedure | `claims/denial_codes.md` |
| `CLM-1.CO-197` | CO-197: Precertification / prior authorization absent | `claims/denial_codes.md` |
| `CLM-1.PR-1` | PR-1: Deductible amount | `claims/denial_codes.md` |
| `CLM-1.PR-2` | PR-2: Coinsurance amount | `claims/denial_codes.md` |
| `CLM-1.PR-3` | PR-3: Copay amount | `claims/denial_codes.md` |
| `CLM-1.OA-23` | OA-23: Primary payer adjustment | `claims/denial_codes.md` |
| `CLM-1.OA-109` | OA-109: Claim not covered by this payer | `claims/denial_codes.md` |
| `CLM-2.0` | Appeals process — overview | `claims/appeals_process.md` |
| `CLM-2.1` | Internal appeal (first-level) | `claims/appeals_process.md` |
| `CLM-2.2` | External review | `claims/appeals_process.md` |
| `CLM-2.3` | Appeal timelines | `claims/appeals_process.md` |

### Prior authorization (`reference/acme_kb/prior_auth/`)

| Section ID | Title | File |
|---|---|---|
| `PA-IDX` | PA index — master table (drugs + procedures requiring PA) | `prior_auth/pa_index.md` |
| `PA-1.0` | Ozempic (semaglutide) — PA policy overview | `prior_auth/policies/ozempic.md` |
| `PA-1.1` | Ozempic — covered indications | `prior_auth/policies/ozempic.md` |
| `PA-1.2` | Ozempic — diagnostic requirements | `prior_auth/policies/ozempic.md` |
| `PA-1.3` | Ozempic — step therapy requirements | `prior_auth/policies/ozempic.md` |
| `PA-1.4` | Ozempic — prescriber & review timeline | `prior_auth/policies/ozempic.md` |
| `PA-2.0` | MRI of lumbar spine — PA policy overview | `prior_auth/policies/mri_spine.md` |
| `PA-2.1` | MRI of lumbar spine — clinical criteria | `prior_auth/policies/mri_spine.md` |
| `PA-2.2` | MRI of lumbar spine — required prior workup | `prior_auth/policies/mri_spine.md` |
| `PA-2.3` | MRI of lumbar spine — review timeline | `prior_auth/policies/mri_spine.md` |

---

## Provenance (per file)

- `benefits/benefit_grid.md` — structure modeled on the CMS SBC template (public). No proprietary plan content.
- `benefits/cost_sharing_terms.md` — definitions paraphrased from HealthCare.gov public materials.
- `claims/denial_codes.md` — subset of the public Washington Publishing Company CARC/RARC list. Selected for diversity across CO/PR/OA adjustment groups.
- `claims/appeals_process.md` — language paraphrased from CMS public guidance on internal/external appeals.
- `prior_auth/pa_index.md`, `policies/*.md` — structure modeled on public payer PA policy indices. Clinical criteria paraphrased to be plausible but not specific to any real payer policy. Acme is fictional.
