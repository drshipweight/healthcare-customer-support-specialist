# Glossary

Plain-English definitions of the healthcare and KB-specific terms used across this workspace. Loaded by stages that need to recognize these terms in member questions and KB content.

---

## Plan & coverage terms

- **PPO (Preferred Provider Organization).** A health plan type that lets members see any provider but pays more (lower member cost-share) when the provider is in-network. Acme Health Plan is a PPO.
- **In-network / out-of-network.** "In-network" providers have a contract with the plan; "out-of-network" providers do not. Out-of-network usually means higher member cost-share, and sometimes no coverage at all.
- **SBC (Summary of Benefits and Coverage).** A standardized one-page-per-side document that every ACA-compliant insurer must publish for each plan. Lists the cost-share for common services. The shape of `benefits/benefit_grid.md` is modeled on this template.
- **EOC (Evidence of Coverage).** The longer-form plan contract that spells out every benefit, exclusion, and limitation. Cited as the authoritative reference behind the SBC.
- **EOB (Explanation of Benefits).** The statement the member gets after a claim is processed. Lists each charge, what the plan paid, what the member owes, and any denial reasons (with CARC/RARC codes). Members often call CS with their EOB in hand.

## Cost-share terms

- **Copay (copayment).** A fixed dollar amount the member pays at the time of service. Example: $30 for a primary care visit.
- **Coinsurance.** A percentage of the allowed amount the member pays. Example: 20% of the allowed amount for inpatient admission.
- **Deductible.** The amount the member pays out-of-pocket each year before the plan starts paying. Once met, copay/coinsurance rules apply.
- **OOP max (out-of-pocket maximum).** The most the member will pay out-of-pocket in a year. Once met, the plan pays 100% of covered services for the rest of the year.
- **Allowed amount.** The maximum the plan will reimburse for a service. In-network providers accept this as full payment; out-of-network providers may balance-bill the member for the difference.

## Claims & adjudication

- **CARC (Claim Adjustment Reason Code).** Codes that explain *why* a claim line was adjusted (denied, reduced, etc.). Maintained by Washington Publishing Company. Examples: `CO-45`, `CO-197`, `PR-1`.
- **RARC (Remittance Advice Remark Code).** Supplemental codes that add detail to CARCs. Examples: `M76`, `N362`.
- **Adjustment group code.** The two-letter prefix on a CARC: `CO` = Contractual Obligation (plan-side responsibility); `PR` = Patient Responsibility (member pays); `OA` = Other Adjustment; `PI` = Payer Initiated. The prefix changes who owes what.

## Prior authorization

- **PA (prior authorization).** A requirement that the plan review and approve a drug or procedure before it's covered. Without an approved PA, the claim is denied (often with CARC `CO-197`).
- **CPT (Current Procedural Terminology).** Five-digit codes for medical procedures. Maintained by the AMA. Example: `72148` = MRI of the lumbar spine without contrast.
- **HCPCS (Healthcare Common Procedure Coding System).** Codes for items not in CPT (e.g., durable medical equipment, certain drugs). Example: `J3490` = unclassified drug.
- **Step therapy.** A PA criterion that requires the member to try less-expensive treatments first before a more expensive one is approved.

## KB & pipeline terms

- **Section ID.** The stable identifier for a KB section. Scheme: `<CATEGORY>-<DOCTYPE>.<SUBNUM>` — e.g., `BEN-1.0`, `CLM-1.CO-197`, `PA-1.4`. `reference/acme_kb/_index.md` is the single source of truth.
- **Cross-reference.** A pointer from one KB section to another, captured in `denial_codes.md`'s `cross_references` column. Used for cross-cutting denials (e.g., CO-197 references the PA index).
- **needs_clarification.** A flag set by `01_intake` when the question's intent is recognizable but key entities are missing. Causes `05_compose` to ask the rep to gather more info from the member rather than producing a KB pointer.
- **Talk-track.** The draft phrasing in `05_compose`'s output that the rep can adapt before speaking to the member. Constrained by `voice_guide.md`.
