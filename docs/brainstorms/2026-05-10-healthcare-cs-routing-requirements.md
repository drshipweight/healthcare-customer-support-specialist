# Healthcare Customer Support Specialist — Requirements

> **Frozen 2026-05-10.** This document was the requirements artifact for the initial build of the workspace. The current state of the workspace is authoritative; this file is preserved as portfolio context (process visibility) and is not maintained.

- **Date:** 2026-05-10
- **Status:** Frozen — initial-build requirements (handed off to `/ce-plan`, plan at [`docs/plans/2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md`](../plans/2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md))
- **Type:** Portfolio / demo piece
- **Methodology:** ICM (Interpretable Context Methodology, Singer 2026, arXiv:2603.16021v2)

---

## Problem

A health-plan customer service representative receives a plain-English question from a member ("Is my MRI covered?", "Why was this claim denied with code CO-197?", "Does my husband need a prior auth for Ozempic?"). The rep must locate the right section of a SupportPoint-style knowledge base before they can answer, and KB navigation is a known driver of average handle time and answer accuracy.

This project builds an agent-driven router that takes the member's question (as the rep heard it) and tells the rep **where to look**, with a quoted snippet and a draft talk-track. The rep stays in the loop as the final authority — the system never speaks to the member.

## Primary actor

Health-plan customer service representative (call-center agent). Not the member. Not a supervisor.

## Goals

- Demonstrate ICM (filesystem-as-control-architecture, 5-layer context hierarchy, plain-text contracts per stage) on a substantive healthcare problem.
- Produce a workspace any reviewer can read end-to-end without running code, by walking numbered stage folders and per-run artifacts.
- Cover three categories with materially different KB shapes so routing is non-trivial: **benefits & coverage**, **claims & denials**, **prior authorization**.
- Ship 3–5 fully-worked example runs reviewers can verify by reading.

## Non-goals (scope boundaries)

### Out of scope for this build
- Member-facing chatbot (system is rep-only).
- Real PHI or any real member data.
- Production reliability features: SLAs, observability, audit trails, RBAC, encryption at rest.
- HIPAA/SOC2 controls (this is a portfolio piece; no live PHI flows).
- Multi-payer support — single fictional plan ("Acme Health Plan").
- Categories beyond the three named (pharmacy/formulary, network, eligibility, billing).
- A separate KB ingestion pipeline (deferred; the KB is hand-authored as markdown).
- Any LLM-fine-tuning or training data work.

### Deferred for later
- A `kb_ingestion/` build-time pipeline that normalizes raw payer documents into the reference layer. Becomes valuable when adding a second payer; not earning its keep at one fictional plan.
- A `06_critique/` verification stage. Useful for a production posture; adds scope without obvious portfolio-demo value.
- Confidence scoring + supervisor escalation branch.
- Pharmacy/formulary, network, eligibility, and billing categories.

### Outside this product's identity
- Generating answers directly to the member. This is a *routing* tool; bypassing the rep changes the product.
- Replacing the KB. The system points into an existing KB; it does not author canonical content.

## Approach summary

**ICM workspace, single 5-stage routing pipeline**, executed via Claude Code (one slash-command/prompt per stage). KB is hand-authored markdown for the fictional Acme Health Plan, with structure modeled on real public formats (SBC, EOC, CARC/RARC denial code tables, payer PA policy indices) and factual filler drawn from CMS / HealthCare.gov public materials.

### Workspace layout (intended)

```
healthcare-customer-support-specialist/
├── 00_workspace.md            ← Layer 0: workspace identity
├── shared/                    ← Layer 1: routing + shared resources
│   ├── intent_taxonomy.md
│   ├── glossary.md
│   ├── rep_persona.md
│   └── voice_guide.md         (resolved during planning — split from rep_persona)
├── 01_intake/   contract.md   ← Layer 2: stage contracts
├── 02_classify/ contract.md
├── 03_route/    contract.md
├── 04_extract/  contract.md
├── 05_compose/  contract.md
├── reference/                 ← Layer 3: stable reference material
│   └── acme_kb/
│       ├── benefits/          (benefit grid, SBC-shaped)
│       ├── claims/            (denial reason code table + appeals guide)
│       └── prior_auth/        (PA policy index keyed on drug/CPT)
└── runs/<run_id>/             ← Layer 4: per-question artifacts
```

(Detailed stage contracts and KB schemas belong in the planning doc, not here.)

### Pipeline stages

| # | Stage | Job | Reads | Writes |
|---|---|---|---|---|
| 01 | `intake` | Normalize raw question; extract entities (drug, CPT/HCPCS, denial code, date, member relationship). | raw question | structured question |
| 02 | `classify` | Pick one intent from taxonomy: `benefits` \| `claims` \| `prior_auth` \| `out_of_scope`. | structured question, taxonomy | intent label + rationale |
| 03 | `route` | Within intent, identify the specific KB doc/section. | intent, entities, KB index | KB pointer(s) |
| 04 | `extract` | Pull the supporting passage(s) from the KB. | KB pointer | quoted snippet |
| 05 | `compose` | Produce rep-facing output: pointer + snippet + suggested talk-track. | snippet, persona, glossary | final answer markdown |

Every stage's output is a human-readable markdown file under `runs/<run_id>/`. Stages run sequentially; each reads only the prior stage's output plus relevant Layer 1/3 context (no full-workspace dumps).

### Output contract (rep-facing)

Each run produces an `answer.md` with three sections:
1. **Where to look** — KB location ("Acme Benefits Guide § 3.2.1") with file path.
2. **What it says** — verbatim quoted passage.
3. **Suggested phrasing** — short, neutral draft the rep can adapt before speaking to the member.

## Categories covered

| Category | KB shape | Example questions |
|---|---|---|
| **Benefits & coverage** | Structured benefit grid (service → copay/coinsurance/deductible logic), SBC-shaped. | "Is my MRI covered?" "What's my copay for a specialist visit?" "Does my plan cover physical therapy?" |
| **Claims & denials** | Denial reason code table (CARC/RARC) + appeals process guide. | "Why was my claim denied with CO-197?" "Can I appeal a denial?" "What does denial code PR-1 mean?" |
| **Prior authorization** | PA policy index keyed on drug name and CPT/HCPCS code; per-policy criteria docs. | "Does Ozempic need prior auth?" "Is PA required for an MRI of the spine?" "How long does PA review take?" |

Three deliberately different shapes — flat lookup table, code-keyed lookup, document index — so the routing stage has meaningful work across categories.

## Knowledge base design

- **Plan name:** Acme Health Plan (fictional).
- **Plan type:** PPO, commercial group plan (chosen because it gives the broadest, most recognizable benefit examples).
- **Content provenance:** structure modeled on real public templates (CMS SBC template, CARC/RARC code list at washingtonpublishing.com, sample payer PA policy indices). Factual content paraphrased from CMS / HealthCare.gov public materials. Nothing copied from a proprietary payer.
- **Storage:** plain markdown under `reference/acme_kb/`. One file per logical KB section. Cross-references by relative path.

## Runtime

- **Execution model:** Claude Code, one prompt invocation per stage. Each stage folder includes its contract (inputs / process / outputs) and a ready-to-paste invocation snippet.
- **No orchestrator binary.** Reviewers can step through stages by triggering Claude Code on each, or read the workspace as a static artifact.
- A future `harness.py` for batch runs is explicitly out of scope; revisit if portfolio reception suggests it would be valuable.

## Example runs (target: 3–5)

At least one example per category, ideally five total:
1. Benefits — "Is my MRI covered?"
2. Benefits — "What's the copay for seeing a specialist?"
3. Claims — "Why was my claim denied with code CO-197?"
4. Prior auth — "Does Ozempic need prior auth for my husband?"
5. Edge case — an ambiguous or multi-intent question to show how routing handles uncertainty (e.g., "I got a bill for an MRI that I thought was covered" — could be benefits or claims).

Each run keeps the full chain of stage outputs in `runs/<run_id>/` so reviewers can audit the intermediate reasoning.

## Success criteria

The build is done when:
1. A reviewer who has read the ICM paper can navigate the workspace and identify each of the 5 ICM context layers without prompting.
2. All 5 stages have a single-job contract that reads cleanly.
3. The KB covers benefits + claims + PA deeply enough that 3–5 realistic rep questions are answerable end-to-end.
4. The example runs each show a clear pointer + snippet + talk-track derived from the KB.
5. A reader unfamiliar with ICM can still understand what the system does from `README.md` + `00_workspace.md` alone.

## Dependencies / assumptions

- **Verified:** the working directory is empty; no prior project structure to integrate with.
- **Assumed (unverified):** reviewers have access to Claude Code (or an equivalent agent harness) to actually run the pipeline. If not, the workspace still reads as a structural artifact.
- **Assumed:** CMS public materials and the CARC/RARC code list remain available at their public URLs through build (no scraping; manual reference only).
- **Open:** whether the intent taxonomy at stage 02 should include an explicit `out_of_scope` label or rely on a separate fallback path. Resolve during planning.
- **Open:** whether the talk-track stage should use a separate `voice_guide.md` under `shared/` or fold tone guidance into `rep_persona.md`. Resolve during planning.

## Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Reviewers see a small synthetic KB and discount realism. | Medium | Structure mirrors real public templates; cite provenance in `00_workspace.md`. |
| 5 stages feel over-engineered for 2–3 categories. | Low-Medium | Each stage's contract is short and single-purpose; the structure is the point. |
| Talk-track drifts toward sounding like advice (compliance smell). | Medium | `rep_persona.md` constrains output to "draft phrasing the rep can adapt"; no medical or financial recommendations. |
| Routing fails on ambiguous questions, embarrassing the demo. | Medium | Include one ambiguous example run that shows how the pipeline degrades (multi-pointer answer, or explicit "rep should clarify"). |
| Building 3 KB shapes balloons in scope. | Medium | Cap each category at the minimum content needed for the example runs. Resist "completeness" instinct. |

## Open product decisions (defer to planning)

- Naming convention for KB section IDs (human-readable vs. coded).
- Whether `runs/` is committed to the repo as fixtures or generated per demo.
- README structure and reader on-ramp order.
