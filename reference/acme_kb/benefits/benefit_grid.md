# `BEN-1.0` — Acme Health Plan Benefit Grid

**Plan year.** 2026.
**Plan type.** PPO commercial.
**Annual deductible.** Individual: $1,500 in-network / $3,000 out-of-network. Family: 2× individual.
**Annual out-of-pocket maximum.** Individual: $6,500 in-network / $13,000 out-of-network. Family: 2× individual.

All copay and coinsurance values below apply *after* the annual deductible has been met, unless the row notes otherwise (e.g., preventive care, which is covered 100% from the first dollar). Definitions for copay, coinsurance, deductible, and OOP max live in `BEN-2.x` (`cost_sharing_terms.md`).

When a service requires prior authorization, the row's **PA notes** column points to `PA-IDX` (the PA index) for the specific policy.

---

## Benefit grid

| Section ID | Service | In-network member cost (after deductible) | Out-of-network member cost (after deductible) | PA notes |
|---|---|---|---|---|
| `BEN-1.1` | Primary care visit | $30 copay | 40% coinsurance | None |
| `BEN-1.2` | Specialist visit | $50 copay | 40% coinsurance | None |
| `BEN-1.3` | Urgent care | $75 copay | 40% coinsurance | None |
| `BEN-1.4` | Emergency room | $300 copay (waived if admitted) | $300 copay (waived if admitted) | None |
| `BEN-1.5` | Inpatient hospital admission | 20% coinsurance | 40% coinsurance | PA required — see `PA-IDX` |
| `BEN-1.6` | Outpatient surgery | 20% coinsurance | 40% coinsurance | PA required for select procedures — see `PA-IDX` |
| `BEN-1.7` | Advanced imaging (MRI / CT / PET) | $300 copay | 40% coinsurance | PA required for non-emergent — see `PA-IDX` (entries `PA-2.x` for spine MRI) |
| `BEN-1.8` | Preventive care (annual physical, screenings, immunizations per ACA list) | 100% covered, no deductible, no copay | 40% coinsurance | None |
| `BEN-1.9` | Lab work (outpatient) | $0 in-network when ordered by a network provider | 40% coinsurance | None |
| `BEN-1.10` | Physical therapy | $50 copay per visit, up to 30 visits/year combined PT/OT/ST | 40% coinsurance | None for first 30 visits; PA required beyond |

---

## Notes for the rep

- **Network qualifier always matters.** When a member asks "what's my copay for X?" without specifying network, the talk-track must name the column being quoted (per `voice_guide.md` Guard 2). The PPO design means out-of-network is covered, but cost-share is materially different.
- **"After deductible" is load-bearing.** Most rows above are post-deductible. Members who haven't met the deductible pay the full allowed amount up to the deductible threshold, then transition to the listed copay or coinsurance. The talk-track must preserve this clause (per `voice_guide.md` Guard 1).
- **Preventive care is the standard exception.** First-dollar coverage with no cost-share, per ACA Section 2713. Cite `BEN-1.8` when the question is about annual physicals, mammograms, colonoscopies (screening, not diagnostic), pediatric immunizations, etc.
- **Advanced imaging needs PA.** Routes to `PA-IDX` for the lookup. Spine MRI specifically lives at `PA-2.x`.
