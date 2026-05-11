# `PA-1.0` — Ozempic (semaglutide) PA policy

**Drug.** Ozempic (semaglutide), GLP-1 receptor agonist.
**Covered indication.** Type 2 diabetes mellitus (T2DM) glycemic control.
**Not covered without separate review.** Weight management (semaglutide for weight management is marketed as Wegovy; PA criteria differ and are not configured in this demo KB).
**Review timeline.** Standard 5 business days; expedited 72 hours.

Acme Health Plan requires prior authorization for Ozempic. The criteria below apply to the patient receiving the drug, whether the patient is the primary member or a covered dependent. Sourced and paraphrased from public payer PA policy structure (CMS Medicare Managed Care Manual Ch. 4 + commonly published commercial-plan PA policies). Acme is fictional.

---

## `PA-1.1` — Covered indications

Ozempic is covered when prescribed for:

1. **Type 2 diabetes mellitus**, as confirmed by laboratory criteria (see `PA-1.2`), AND
2. The prescriber has determined that Ozempic is appropriate for the patient's glycemic management, AND
3. Step-therapy requirements have been met (see `PA-1.3`).

Ozempic is **not** covered under this policy for:

- Weight management (separate policy required; not configured in this demo).
- Type 1 diabetes (not an indicated use).
- Pediatric use (patient must be ≥ 18).

---

## `PA-1.2` — Diagnostic requirements

Prior authorization requests must include documentation of:

1. **Confirmed Type 2 diabetes diagnosis**, supported by either:
   - HbA1c ≥ 6.5% on two separate occasions, OR
   - Fasting plasma glucose ≥ 126 mg/dL on two separate occasions, OR
   - Random plasma glucose ≥ 200 mg/dL with classic hyperglycemia symptoms.
2. **Current HbA1c value** within the last 90 days.
3. **Patient age ≥ 18** at the time of prescription.

---

## `PA-1.3` — Step therapy requirements

Before Ozempic is approved, the patient must have had a documented trial of, OR a documented contraindication to:

1. **Metformin** (or metformin-containing combination) at a therapeutic dose for ≥ 3 months, AND
2. **At least one additional non-GLP-1 oral antidiabetic** (e.g., sulfonylurea, SGLT2 inhibitor, DPP-4 inhibitor) for ≥ 3 months.

The "documented trial" standard means the prescriber has notes showing prior use, the dose, the duration, and the outcome (inadequate glycemic control or intolerance). The "documented contraindication" standard means there's a clinical reason the patient cannot take the step-therapy medication (e.g., renal impairment for metformin).

---

## `PA-1.4` — Prescriber and review timeline

**Prescriber type.** Ozempic PA requests are accepted from any licensed prescriber qualified to manage diabetes (typically: primary care physicians, endocrinologists, advanced practice providers in primary or endocrine care).

**How to submit.** Provider portal (preferred) or fax to the PA team using the form referenced in the provider portal. The submission must include: the diagnostic documentation from `PA-1.2`, the step-therapy documentation from `PA-1.3`, and a brief clinical rationale.

**Review timeline.**

| Type | Decision deadline |
|---|---|
| Standard (most cases) | 5 business days |
| Expedited (where delay would jeopardize health) | 72 hours |

**Approval duration.** If approved, the authorization is valid for **12 months**, after which a re-authorization with current HbA1c is required.

---

## Notes for the rep

- **The most common gating criterion is step therapy** (`PA-1.3`). When a member asks "will Ozempic be approved?", the realistic answer is "yes, if the prescriber documents that you've tried metformin and one other non-GLP-1 medication, or that there's a clinical reason you couldn't try them."
- **Dependent coverage works the same as primary member.** The criteria attach to the patient. The PA is submitted under the patient's coverage, but no eligibility check is required from CS to answer "does my husband need PA?" — the answer is yes for any covered patient under the policy.
- **Weight management is a separate question.** If the prescriber is requesting Ozempic for weight loss (not T2DM), this policy doesn't apply. Direct the member to ask the prescriber whether the prescription is for diabetes management or weight management; the answer changes the policy that applies.
