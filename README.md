# Healthcare CS Support Specialist

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Status.** Portfolio artifact — five stages, seven worked-example runs, one fictional payer. Stable and scope-frozen; not for production use.

An [ICM](https://arxiv.org/abs/2603.16021) workspace that routes plain-English health-plan member questions to the right section of a knowledge base, with a quoted supporting passage and a draft talk-track for the customer service representative. Built as a portfolio piece — the deliverable is the workspace itself, not an application.

## What you're looking at

This repository is the system. Every directory is a piece of architecture; every markdown file is a piece of behavior. There is no application binary, no orchestrator, no test suite — by design. The pipeline is the folder structure.

A reviewer can read the workspace end-to-end without running anything. A reviewer with Claude Code (or any agent harness that can paste a contract and follow instructions) can also re-run any stage as a verification step. Both modes are first-class.

The system covers three categories of CS question — **benefits & coverage**, **claims & denials**, and **prior authorization** — for a fictional PPO commercial plan called **Acme Health Plan**. Acme is not real. No proprietary content is copied; structure follows public templates (CMS SBC, Washington Publishing CARC/RARC, CMS public PA-policy guidance).

## Reviewer on-ramp (5 minutes)

Read these three files in order. They cover the whole system:

1. **[`runs/20260510-001-mri-covered/05_compose-answer.md`](runs/20260510-001-mri-covered/05_compose-answer.md)** — The simplest example run's final output. Shows what the pipeline produces.
2. **[`02_classify/contract.md`](02_classify/contract.md)** — A representative stage contract. Shows how each pipeline stage is structured (six-section schema).
3. **[`reference/acme_kb/_index.md`](reference/acme_kb/_index.md)** — The KB catalog. Shows the section ID scheme and the shape of content across the three categories.

After those three files, `00_workspace.md` is the canonical home for workspace conventions (run-artifact naming, the `00_question.md` format, the voice/persona split rationale).

## Mapping to the ICM paper

| ICM Layer | Role | Directory in this workspace | Example file |
|---|---|---|---|
| **0** — Workspace identity | One file that orients any reader | repo root | `00_workspace.md` |
| **1** — Task routing + shared resources | Stable per-stage context | `shared/` | `shared/intent_taxonomy.md` |
| **2** — Stage-specific contracts | Numbered folders, one per pipeline stage | `01_intake/` … `05_compose/` | `02_classify/contract.md` |
| **3** — Stable reference material | The KB itself | `reference/acme_kb/` | `reference/acme_kb/_index.md` |
| **4** — Per-run working artifacts | One directory per question, full stage chain | `runs/<run_id>/` | `runs/20260510-003-denial-co197/04_extract.md` |

Every numbered stage folder contains exactly one `contract.md` with the same six-section schema (`Purpose | Inputs | Process | Outputs | Failure modes | Invocation`). Each stage reads only the files its contract names — never the whole workspace.

## Pipeline walkthrough

```mermaid
flowchart TD
    Q["<b>00_question.md</b><br/><i>rep types the member's question</i>"]
    I["<b>01_intake</b><br/><i>normalize; extract entities;<br/>flag needs_clarification</i>"]
    C["<b>02_classify</b><br/><i>pick intent: benefits / claims /<br/>prior_auth / out_of_scope</i>"]
    R["<b>03_route</b><br/><i>intent + entities → KB section IDs<br/>(or empty pointers)</i>"]
    E["<b>04_extract</b><br/><i>resolve via _index.md;<br/>quote passages verbatim</i>"]
    P["<b>05_compose</b><br/><i>where to look + what it says +<br/>suggested talk-track</i>"]
    N["<b>Normal</b><br/>KB pointer + quote + talk-track"]
    O["<b>Out-of-scope</b><br/>warm-transfer talk-track"]
    CL["<b>Needs-clarification</b><br/>question for the rep to ask the member"]
    Q --> I --> C --> R --> E --> P
    P --> N
    P --> O
    P --> CL
```

Three distinct output branches at `05_compose`:
- **Normal** — pipeline produces a KB pointer + quoted passage + talk-track. Most runs.
- **Out-of-scope** — question is outside the three configured categories. Talk-track is a warm-transfer suggestion.
- **Needs-clarification** — question is recognizably within scope but missing the entities to answer. Talk-track is a clarification question for the rep to ask the member.

Run #5 (`mri-bill-ambiguous`) is the canonical needs-clarification example; run #6 (`dr-smith-network`) is the canonical out-of-scope example.

## The seven example runs

| Run | Question | Branch | Demonstrates |
|---|---|---|---|
| [001](runs/20260510-001-mri-covered/) | "Is my MRI covered?" | Normal — benefits | Benefit-grid lookup. Voice guide Guard 1 (preserve "after deductible"). |
| [002](runs/20260510-002-specialist-copay/) | "What's the copay for seeing a specialist?" | Normal — benefits | Same KB, different cell. Voice guide Guard 2 (name network qualifier). |
| [003](runs/20260510-003-denial-co197/) | "Why was my claim denied with code CO-197?" | Normal — claims, cross-cutting | Denial-code lookup + `cross_references` column pulls PA index and appeals passages. "You may also want to check…" callout in talk-track. |
| [004](runs/20260510-004-ozempic-pa/) | "Does Ozempic need prior auth for my husband?" | Normal — prior auth | PA-index lookup + policy detail. Voice guide Guard 3 (name criteria gate). Member-relationship reference does not require eligibility check. |
| [005](runs/20260510-005-mri-bill-ambiguous/) | "I got a bill for an MRI that I thought was covered." | Needs-clarification | Intake flags missing entities; chain short-circuits to clarification talk-track that asks the rep to get the denial code from the member. |
| [006](runs/20260512-006-dr-smith-network/) | "Is Dr. Smith in my network?" | Out-of-scope | Network / provider-directory question — outside the three configured categories. Compose produces a warm-transfer talk-track to the provider team. |
| [007](runs/20260512-007-mri-denial-co50/) | "I got a denial CO-50 on my MRI. Isn't that supposed to be a covered service?" | Normal — claims + benefits | Two intents with full entities present: `secondary_intent` fires. Routes to `CLM-1.CO-50` (primary) and `BEN-1.7` (secondary); appeals cross-reference pulled automatically. |

## How to step the pipeline manually (optional)

The committed `runs/` artifacts are hand-authored fixtures showing what the pipeline should produce. To verify the pipeline behaves as documented, you can re-run any stage in Claude Code:

1. Open the relevant `contract.md` (e.g., `02_classify/contract.md`).
2. Copy the `Invocation` block at the bottom of the contract into a Claude Code prompt. Substitute `<run_id>` with an existing run (e.g., `20260510-001-mri-covered`).
3. Compare the model's output to the committed `02_classify.md` in that run directory.

Exact phrasing may differ between re-runs (LLM output isn't deterministic), but the **structure** of the output should match the producing stage's `Outputs` schema exactly. This is a conformance test, not an equivalence test.

A worked example of this verification — a captured re-run of `02_classify` on run 001 plus a structured comparison against the committed fixture — lives at [`runs/20260510-001-mri-covered/verifications/`](runs/20260510-001-mri-covered/verifications/). Reviewers who want to see what a passing conformance check looks like before running their own can start there.

You do not need any special tool permissions, slash commands, or orchestrator binaries. The pipeline is the folder structure; everything else is bring-your-own-agent.

## Non-goals

The workspace deliberately does NOT include:

- A member-facing chatbot. This is a rep-only tool.
- Real PHI or any real member data. Acme Health Plan is fictional.
- Production reliability features (SLA, monitoring, audit logs, RBAC, encryption).
- A KB ingestion pipeline (the KB is hand-authored markdown).
- A `06_critique` stage, confidence scoring, or supervisor escalation logic.
- Pharmacy/formulary, network, eligibility, or billing categories.
- A Python harness or any orchestrator code.
- CI/CD, automated tests, or runtime dependencies.

These are not gaps; they are scope. The deepened plan at `docs/plans/2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md` explains each non-goal and where deferred features (e.g., a `kb_ingestion/` twin pipeline for onboarding additional payers) would fit if extended.

## Sources & provenance

- **ICM methodology.** Singer, 2026. *Interpretable Context Methodology*, arXiv:2603.16021v2.
- **Benefit grid structure.** CMS Summary of Benefits and Coverage (SBC) standardized template — public domain.
- **Denial code list.** Washington Publishing Company CARC/RARC code list — publicly maintained, free to reference.
- **Appeals language.** CMS public guidance on internal/external appeals (federal-floor standard for ACA-compliant plans) — public domain.
- **PA policy structure.** CMS Medicare Managed Care Manual, Chapter 4 — public domain.
- **Voice / tone source.** HealthCare.gov plain-English explainers — public domain.

No content is copied verbatim from any proprietary payer source. Acme Health Plan is fictional; resemblance to any real plan is coincidental.

## Repository layout

```
healthcare-cs-support-specialist/
├── README.md                    ← you are here
├── 00_workspace.md              ← Layer 0: workspace identity & conventions
├── shared/                      ← Layer 1
│   ├── intent_taxonomy.md
│   ├── glossary.md
│   ├── rep_persona.md
│   └── voice_guide.md
├── 01_intake/  contract.md      ← Layer 2: stage contracts
├── 02_classify/contract.md
├── 03_route/   contract.md
├── 04_extract/ contract.md
├── 05_compose/ contract.md
├── reference/                   ← Layer 3
│   └── acme_kb/
│       ├── _index.md            ← single source of truth for section IDs
│       ├── benefits/
│       ├── claims/
│       └── prior_auth/
├── runs/                        ← Layer 4: 7 worked example runs
│   ├── 20260510-001-mri-covered/
│   │   └── verifications/       ← conformance re-run + comparison notes
│   ├── 20260510-002-specialist-copay/
│   ├── 20260510-003-denial-co197/
│   ├── 20260510-004-ozempic-pa/
│   ├── 20260510-005-mri-bill-ambiguous/
│   ├── 20260512-006-dr-smith-network/
│   └── 20260512-007-mri-denial-co50/
└── docs/
    ├── brainstorms/             (requirements doc — origin of this build)
    └── plans/                   (implementation plan — what was built)
```
