# Healthcare Customer Support Specialist

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Status.** Portfolio artifact: five pipeline stages, seven worked-example runs, one fictional payer. Scope-frozen. Not for production use.

An [ICM](https://arxiv.org/abs/2603.16021) workspace that routes plain-English health-plan member questions to the right section of a knowledge base, returns a verbatim supporting passage, and drafts a talk-track for the customer service rep. The deliverable is the workspace itself, not an application.

## What you're looking at

The pipeline is the folder structure: numbered stage directories, hand-authored contracts, a hand-authored KB, and run artifacts that an agent writes. No binary, no orchestrator, no test suite.

A reviewer can read the workspace end-to-end without running anything. A reviewer with Claude Code (or any agent harness that follows `AGENTS.md`) can also re-run any stage for verification.

The system covers three CS question categories (**benefits & coverage**, **claims & denials**, **prior authorization**) for a fictional PPO commercial plan called **Acme Health Plan**. Acme is not real and no proprietary content is copied. Structure follows public templates: CMS SBC, Washington Publishing CARC/RARC, CMS PA-policy guidance.

![Auto-flow handling the question "How much is an ER visit going to run me?" — the agent classifies it as a member question, allocates run-id 20260512-008-er-visit-cost, walks stages 01–05, and returns the BEN-1.4 KB pointer, the verbatim benefit-grid row, and a rep-facing talk-track, with links to the full artifact and per-stage audit log.](docs/screenshots/sample-run-er-visit-cost.png)

*A rep types a question; the auto-flow allocates a `run-id`, walks stages 01–05, and replies with the final answer plus links to the full artifact and per-stage audit log. Shown in Claude Code via [`AGENTS.md`](AGENTS.md). Codex, Cursor, and other agentic harnesses behave the same.*

## Reviewer on-ramp (5 minutes)

Three files cover the whole system:

1. **[`runs/20260510-001-mri-covered/05_compose-answer.md`](runs/20260510-001-mri-covered/05_compose-answer.md)**: the simplest run's final output. What the pipeline produces.
2. **[`02_classify/contract.md`](02_classify/contract.md)**: a representative stage contract. The five-section schema every stage shares.
3. **[`reference/acme_kb/_index.md`](reference/acme_kb/_index.md)**: the KB catalog. Section ID scheme and shape of content.

`00_workspace.md` documents workspace conventions: run-artifact naming, the `00_question.md` format, the voice/persona split.

## Mapping to the ICM paper

| ICM Layer | Role | Directory in this workspace | Example file |
|---|---|---|---|
| **0** — Workspace identity | One file that orients any reader | repo root | `00_workspace.md` |
| **1** — Task routing + shared resources | Stable per-stage context | `shared/` | `shared/intent_taxonomy.md` |
| **2** — Stage-specific contracts | One numbered folder per pipeline stage | `01_intake/` … `05_compose/` | `02_classify/contract.md` |
| **3** — Stable reference material | The KB itself | `reference/acme_kb/` | `reference/acme_kb/_index.md` |
| **4** — Per-run working artifacts | One directory per question, full stage chain | `runs/<run_id>/` | `runs/20260510-003-denial-co197/04_extract.md` |

Every numbered stage folder contains exactly one `contract.md` with the same five-section schema (`Purpose | Inputs | Process | Outputs | Failure modes`). Each stage reads only the files its contract names. Paste-friendly invocation prompts for harnesses without `AGENTS.md` support live under "Running the pipeline" below.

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

Three output branches at `05_compose`:
- **Normal**: KB pointer + quoted passage + talk-track. Most runs.
- **Out-of-scope**: talk-track is a warm-transfer suggestion.
- **Needs-clarification**: talk-track is a question for the rep to ask the member.

## The seven example runs

| Run | Question | Branch | Demonstrates |
|---|---|---|---|
| [001](runs/20260510-001-mri-covered/) | "Is my MRI covered?" | Normal — benefits | Benefit-grid lookup. Voice guide Guard 1 (preserve "after deductible"). |
| [002](runs/20260510-002-specialist-copay/) | "What's the copay for seeing a specialist?" | Normal — benefits | Same KB, different cell. Voice guide Guard 2 (name network qualifier). |
| [003](runs/20260510-003-denial-co197/) | "Why was my claim denied with code CO-197?" | Normal — claims, cross-cutting | Denial-code lookup + `cross_references` column pulls PA index and appeals passages. "You may also want to check…" callout in talk-track. |
| [004](runs/20260510-004-ozempic-pa/) | "Does Ozempic need prior auth for my husband?" | Normal — prior auth | PA-index lookup + policy detail. Voice guide Guard 3 (name criteria gate). Member-relationship reference does not require eligibility check. |
| [005](runs/20260510-005-mri-bill-ambiguous/) | "I got a bill for an MRI that I thought was covered." | Needs-clarification | Intake flags missing entities; chain short-circuits to clarification talk-track that asks the rep to get the denial code from the member. |
| [006](runs/20260512-006-dr-smith-network/) | "Is Dr. Smith in my network?" | Out-of-scope | Network / provider-directory question, outside the three configured categories. Compose produces a warm-transfer talk-track to the provider team. |
| [007](runs/20260512-007-mri-denial-co50/) | "I got a denial CO-50 on my MRI. Isn't that supposed to be a covered service?" | Normal — claims + benefits | Two intents with full entities present: `secondary_intent` fires. Routes to `CLM-1.CO-50` (primary) and `BEN-1.7` (secondary); appeals cross-reference pulled automatically. |

## Running the pipeline

Three paths: a **Quick path** for harnesses that auto-load `AGENTS.md`, a **Manual path** for harnesses that don't, and a **Verification path** for re-running a committed fixture.

### Quick path (any agentic harness)

Claude Code, Codex, Cursor, Continue, Aider, and other agentic CLI/IDEs that auto-load project instructions all read the runbook at [`AGENTS.md`](AGENTS.md). ([`CLAUDE.md`](CLAUDE.md) is a thin pointer for Claude Code's convention.) Open the folder, type a member's question, and the agent creates the run directory, writes `00_question.md`, walks all 5 stages, writes a per-stage audit log to `runs/<run_id>/_audit.md`, and replies with the final answer pasted into chat. Typical runtime is under 90 seconds.

Workspace-meta questions ("what does this workspace do?", "show me run 003") and verification re-runs are handled normally; the auto-flow only fires on member-style questions. Ambiguous inputs get a one-line confirmation before any files are written.

**Optional warm-up.** Typing `warm up` (also: `warmup`, `preload`, `boot up`) as the first message of a session loads all 5 stage contracts, the 4 `shared/*.md` files, and every KB section in a single parallel `Read` (17 files, one tool call). The first question then runs against a warm Anthropic prompt cache, so its Step-3 input tokens hit cache instead of being processed cold. Tool calls and per-stage generation are unchanged. Cache TTL is roughly 5 minutes, so warm up close to expected use. Details: [`AGENTS.md`](AGENTS.md) → "Bucket D".

### Asking a new question (manual / harnesses without AGENTS.md support)

1. **Create the run directory.** `runs/YYYYMMDD-NNN-<short-slug>/` per [`00_workspace.md`](00_workspace.md), e.g. `runs/20260512-008-physical-therapy-visits/`. The slug is a hint, not a category.
2. **Write `00_question.md` inside it.** Format documented in [`00_workspace.md`](00_workspace.md): a `# Question` heading, the verbatim member question, and an optional `> Context:` blockquote with anything the rep already knows (claim ID, plan tier, denial code from the EOB). No frontmatter.
3. **Run each stage in order, 01 → 02 → 03 → 04 → 05.** For each stage, copy the fenced block from "Per-stage Invocation blocks" below, substitute `<run_id>` with your run directory name, and run it. Each stage writes its output file into the run directory; the next stage reads it.
4. **Read `05_compose-answer.md`.** The final rep-facing artifact: KB pointer + quoted passage + suggested talk-track (or a clarification question, or a warm-transfer talk-track).

Don't try to shortcut by attaching `00_workspace.md` and asking the question. The pipeline is staged on purpose; each stage's agent needs that stage's `contract.md` to produce a correctly-structured output.

### Per-stage Invocation blocks

Paste-friendly invocation prompts for each stage, used by the Manual path and the Verification path. Substitute `<run_id>` with your run directory name (e.g. `20260512-008-physical-therapy-visits`).

#### 01_intake

```
Read 01_intake/contract.md and follow it. Inputs:
- runs/<run_id>/00_question.md
- shared/glossary.md

Produce runs/<run_id>/01_intake.md per the Outputs schema in the contract.
```

#### 02_classify

```
Read 02_classify/contract.md and follow it. Inputs:
- runs/<run_id>/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md

Produce runs/<run_id>/02_classify.md per the Outputs schema in the contract.
```

#### 03_route

```
Read 03_route/contract.md and follow it. Inputs:
- runs/<run_id>/02_classify.md
- runs/<run_id>/01_intake.md
- shared/rep_persona.md
- reference/acme_kb/_index.md

Produce runs/<run_id>/03_route.md per the Outputs schema in the contract.
```

#### 04_extract

```
Read 04_extract/contract.md and follow it. Inputs:
- runs/<run_id>/03_route.md
- reference/acme_kb/_index.md
- (the KB files referenced by resolved section IDs)

Produce runs/<run_id>/04_extract.md per the Outputs schema in the contract.
Verbatim quoting is required; do not paraphrase KB content in this stage.
```

#### 05_compose

```
Read 05_compose/contract.md and follow it. Inputs:
- runs/<run_id>/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md

Produce runs/<run_id>/05_compose-answer.md per the appropriate branch in the contract.
Verify the talk-track against voice_guide.md's three substantive guards before finalizing.
```

### Verifying a committed run (conformance test)

The committed `runs/` artifacts are hand-authored fixtures showing what the pipeline should produce. To verify the pipeline behaves as documented, re-run any stage against an existing run:

1. Open the stage's `contract.md` for schema reference.
2. Copy that stage's fenced block from "Per-stage Invocation blocks" above. Substitute `<run_id>` with an existing run (e.g. `20260510-001-mri-covered`).
3. Compare the model's output to the committed file in that run directory.

LLM output isn't deterministic, so exact phrasing will differ between re-runs. The output's **structure** should match the stage's `Outputs` schema. This is a conformance check, not equivalence.

A worked example, a re-run of `02_classify` on run 001 with a structured comparison against the committed fixture, lives at [`runs/20260510-001-mri-covered/verifications/`](runs/20260510-001-mri-covered/verifications/).

No special tool permissions, slash commands, or orchestrator binaries are required.

## Non-goals

The workspace deliberately does NOT include:

- A member-facing chatbot. This is a rep-only tool.
- Real PHI or any real member data.
- Production reliability features (SLA, monitoring, RBAC, encryption).
- A KB ingestion pipeline. The KB is hand-authored markdown.
- A `06_critique` stage, confidence scoring, or supervisor escalation.
- Pharmacy/formulary, network, eligibility, or billing categories.
- A Python harness or any orchestrator code.
- CI/CD, automated tests, or runtime dependencies.

These are scope decisions, not omissions. The plan at `docs/plans/2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md` covers each one and where deferred features (e.g. a `kb_ingestion/` twin pipeline for onboarding additional payers) would fit.

## Sources & provenance

- **ICM methodology.** Singer, 2026. *Interpretable Context Methodology*, arXiv:2603.16021v2.
- **Benefit grid structure.** CMS Summary of Benefits and Coverage (SBC) template (public domain).
- **Denial code list.** Washington Publishing Company CARC/RARC (publicly maintained, free to reference).
- **Appeals language.** CMS public guidance on internal/external appeals (public domain).
- **PA policy structure.** CMS Medicare Managed Care Manual, Chapter 4 (public domain).
- **Voice / tone source.** HealthCare.gov plain-English explainers (public domain).

Acme Health Plan is fictional; resemblance to any real plan is coincidental.

## Repository layout

```
healthcare-customer-support-specialist/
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
