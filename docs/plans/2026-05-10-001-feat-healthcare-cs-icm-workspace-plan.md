---
title: "feat: Healthcare Customer support specialist ICM workspace"
type: feat
status: frozen
date: 2026-05-10
deepened: 2026-05-10
frozen: 2026-05-10
origin: docs/brainstorms/2026-05-10-healthcare-cs-routing-requirements.md
---

# feat: Healthcare Customer support specialist ICM workspace

> **Frozen 2026-05-10.** This document was the implementation plan for the initial build of the workspace. The current state of the workspace is authoritative; this file is preserved as portfolio context (process visibility) and is not maintained.

## Overview

Build a portfolio-grade ICM (Interpretable Context Methodology) workspace that routes plain-English health-plan member questions — as heard by a customer service representative — to the right section of a SupportPoint-style knowledge base, with a quoted supporting passage and a draft talk-track. The system is rep-facing only; the rep remains the final authority before anything is said to the member.

The build deliverable is a self-contained directory whose **structure is the system**: numbered stage folders, a 5-layer context hierarchy, plain-text contracts. A reviewer should be able to read the workspace end-to-end without running code and identify each ICM layer unprompted. Optional Claude Code invocations let a reviewer step the pipeline one stage at a time.

---

## Problem Frame

Customer service reps in health-plan call centers spend significant call time locating the right KB section before they can answer a member's question. KB navigation is a recognized driver of average handle time and answer accuracy. This project demonstrates how ICM — the filesystem-as-control-architecture methodology from arXiv:2603.16021v2 — applies to that routing problem, using a fictional plan ("Acme Health Plan") whose KB structure mirrors real public document formats (SBC, EOC, CARC/RARC code list, payer PA policy indices).

Per the origin doc, the system covers three categories with deliberately different KB shapes: **benefits & coverage** (structured grid), **claims & denials** (code lookup table), and **prior authorization** (policy-document index).

---

## Requirements Trace

- R1. Demonstrate ICM (filesystem-as-architecture, 5-layer context hierarchy, plain-text per-stage contracts) on a substantive healthcare CS problem (origin: Goals).
- R2. Workspace is readable end-to-end as a static artifact; a reviewer who has read the ICM paper can identify each of the 5 context layers unprompted (origin: Success criteria #1, #5).
- R3. Cover **benefits**, **claims/denials**, **prior auth** with materially different KB shapes (origin: Goals + Categories table).
- R4. Output of each run is `pointer + quoted snippet + suggested talk-track` (origin: Output contract).
- R5. Ship 5 fully-worked example runs that reviewers can audit by reading intermediate stage outputs (origin: Goals + Example runs).
- R6. Execution model is Claude Code, one invocation per stage; no orchestrator binary (origin: Runtime).
- R7. Hand-authored KB only; no `kb_ingestion/` pipeline this round (origin: Non-goals + Deferred for later).
- R8. Rep persona enforces "draft phrasing the rep can adapt"; no medical/financial recommendations to members (origin: Risks → talk-track drift mitigation).
- R9. Pipeline degrades cleanly on ambiguous / multi-intent / out-of-scope questions; one example run demonstrates this (origin: Risks + Example runs #5).

---

## Scope Boundaries

- No member-facing chatbot — rep is the only audience.
- No real PHI; Acme Health Plan is entirely fictional.
- No production reliability features (SLA, monitoring, audit logs, RBAC, encryption).
- No `kb_ingestion/` build-time pipeline (deferred for later, per origin).
- No `06_critique/` verification stage (deferred for later, per origin).
- No confidence scoring or supervisor escalation branch (deferred for later, per origin).
- No pharmacy/formulary, network, eligibility, or billing categories (deferred for later, per origin).
- No Python harness or shell orchestrator — pipeline is read-only or driven manually via Claude Code prompts.
- No LLM fine-tuning, training data work, or retrieval-index machinery (plain markdown only).
- No CI/CD, tests-as-code, dependencies — this workspace is content, not an app.

### Deferred to Follow-Up Work

- `kb_ingestion/` twin pipeline that normalizes a real payer's docs into the reference layer — slated for "phase 2" if portfolio reception suggests it would land well.
- A small `harness.py` for batch execution of example runs — only if a reviewer asks for batch demoability.
- A second category (pharmacy/formulary is the strongest add) — only if a reviewer wants to see scale.

---

## Context & Research

### Relevant Code and Patterns

- **No existing codebase.** Repo was confirmed empty during brainstorm; this is greenfield. No internal patterns to inherit; ICM paper itself is the pattern source.

### Institutional Learnings

- `docs/solutions/` does not yet exist for this project; no prior learnings apply.

### External References

- **ICM paper** (arXiv:2603.16021v2, "Interpretable Context Methodology", Singer 2026). Five-layer hierarchy: Layer 0 (workspace identity), Layer 1 (routing + shared resources), Layer 2 (stage contracts), Layer 3 (stable reference material), Layer 4 (per-run artifacts). Each stage = one job; outputs are plain markdown files; agents load only stage-relevant context to prevent "lost in the middle" degradation.
- **SBC (Summary of Benefits and Coverage)** — standardized template from CMS that all ACA-compliant insurers must publish. Public domain. Provides the benefit-grid shape for `reference/acme_kb/benefits/`.
- **CARC / RARC code list** — Claim Adjustment Reason Codes and Remittance Advice Remark Codes maintained at washingtonpublishing.com. Public. Provides the denial-code-table shape for `reference/acme_kb/claims/`.
- **Public PA policy indices** — most large payers publish prior-authorization policy lists; we model structure on these without copying content. Public domain CMS guidance (Medicare Managed Care Manual Chapter 4) backs the criteria language.
- **HealthCare.gov FAQs** — narrative health-plan explanations in plain English. Public domain. Source of paraphrased filler content.

All cited sources are US-government public domain or publicly published payer templates. No proprietary content copied.

---

## Key Technical Decisions

- **Resolve open question #1 from origin: stage `02_classify` emits one of four labels — `benefits` | `claims` | `prior_auth` | `out_of_scope`.** Rationale: ICM's "one stage = one job" principle is preserved when "out of scope" is a legitimate classification answer rather than a separate fallback stage. `out_of_scope` covers questions outside the three configured categories (e.g., eligibility, billing). A *separate* condition — "category fits but no KB section matches" — is handled at `03_route` (see below), not at classify.
- **`03_route` empty-pointers path is explicit.** When the classified intent is valid but no KB section matches the entities (e.g., `primary_intent = claims` for a denial code not in the 8–12-code subset), `03_route` writes `pointers: []` plus a rationale naming what was searched. This signals the downstream stages, not a classifier failure. `05_compose` handles this case with a defined "needs-clarification" branch: acknowledge the gap, suggest the rep ask the member for more specifics (e.g., "could you read me the full denial code from the EOB?"), or escalate to a specialist. Two distinct gaps — "outside categories" (caught by classify's `out_of_scope` label) and "inside category but unknown to KB" (caught by route's empty pointers) — get distinct compose responses.
- **Resolve open question #2 from origin: split tone into `shared/voice_guide.md`, separate from `shared/rep_persona.md`.** Rationale: ICM's "agents load only stage-relevant context" principle argues against bundling voice constraints with persona, since only `05_compose` needs voice. Persona is loaded by 02/03/05; voice is loaded by 05 alone. Tradeoff: in a static-read portfolio, two persona-ish files create marginal reviewer friction. `00_workspace.md` explicitly notes the split rationale so reviewers understand the design choice.
- **`01_intake` may emit `needs_clarification: true`** when the question lacks entities needed to discriminate within its intent (e.g., "I got a bill for an MRI I thought was covered" — no denial code, no claim ID). Later stages pass this flag through; `05_compose` produces a clarification output ("Ask the member for the denial code on the EOB; once you have it, look up CO-/PR-/OA- in `denial_codes.md`"). This is the honest answer for genuinely ambiguous questions — strictly stronger than a dual-pointer hand-wave. Replaces the earlier "classifier emits `secondary_intent` to handle ambiguity" approach for entity-missing cases. Classify may still emit `secondary_intent` when two intents apply with full entities (rare), but the primary ambiguity path is now intake's `needs_clarification`.
- **Per-run artifact directory naming: `runs/YYYYMMDD-NNN-<short-slug>/`.** Each stage writes one or two markdown files into the run directory (e.g., `02_classify.md`, `05_compose-answer.md`). All artifacts plain markdown; no JSON sidecars. Reviewers read the directory top-to-bottom.
- **`05_compose-answer.md` naming exception.** Stages 01–04 output is named `<NN>_<stage>.md` (e.g., `01_intake.md`). Stage 05's output is `05_compose-answer.md` (not `05_compose.md`) to flag that this is the final rep-facing answer, not just another intermediate artifact. Reviewers should expect this naming asymmetry.
- **Stage contracts use a fixed 6-section schema:** `Purpose`, `Inputs`, `Process`, `Outputs`, `Failure modes`, `Invocation`. Each stage's `Outputs` section is the **canonical I/O contract** for the next stage — it specifies field names, types, and shape. Downstream stages' `Inputs` sections cite the predecessor's file by path only, not by restating the schema. Single source of truth for I/O lives in the producing stage's `Outputs` section.
- **KB section ID scheme: `<CATEGORY>-<DOCTYPE>.<SUBNUM>`** — e.g., `BEN-1.0` (Acme Benefits Grid §1.0), `CLM-2.3` (Acme Claims Guide §2.3), `PA-1.4` (Acme PA Policy §1.4). IDs are stable across edits. `reference/acme_kb/_index.md` is the single source of truth; every KB file's content begins with its section ID. `03_route` emits section IDs only (no file paths). `04_extract` reads `_index.md` to resolve section IDs to current file paths before extracting — so KB file renames update only `_index.md` without invalidating committed example runs.
- **Cross-cutting denial codes use a `cross_references` column.** Some denial codes (notably CO-197 "precertification absent") require context from `pa_index.md`, `benefit_grid.md`, or `appeals_process.md` to answer fully. Rather than inlining that content into `denial_codes.md` or routing across intents, each denial code row has an optional `cross_references` column listing relevant section IDs. `05_compose` surfaces these as a "You may also want to check…" callout in the talk-track. Keeps single-intent routing intact while not pretending CS questions cleanly decompose.
- **Demo runtime: read-only static fixtures.** The 5 example runs in `runs/` are committed hand-authored markdown that demonstrate what the pipeline *should* produce. Reviewers can: (a) read the workspace as a static artifact (default), or (b) re-run any stage by pasting the contract's `Invocation` block into Claude Code and saving the model's output to the run directory manually — a copy-paste-save verification path. The README documents (b) as an optional verification step, not the primary demo path. No Write-tool permissions required; no orchestrator binary.
- **`voice_guide.md` enforces three substantive guards** (in addition to tone constraints): (1) *Preserve conditional clauses verbatim* — if the KB row says "after deductible" or "after step therapy", the talk-track must include the same condition. (2) *Name the network qualifier* — when the benefit grid has in-network and out-of-network columns and the member's network status is unknown, the talk-track explicitly says "for in-network providers, …" rather than picking a column silently. (3) *Name the criteria gate for PA answers* — if a PA policy has criteria (e.g., step therapy, BMI threshold), the talk-track surfaces "PA is required, and the prescriber will need to document [criteria]" rather than just "yes, PA is required." These guards mitigate paraphrase-induced misrepresentation without a separate critique stage.
- **Claude Code invocation = per-stage user prompt** with explicit file references. Each `contract.md` ends with a ready-to-paste prompt block that names the prior stage's output file and the relevant Layer 1/3 files. No tool-permission gymnastics; no slash-commands required.
- **KB cost-sharing logic is described in prose**, not encoded as a calculator. The example runs answer "Is X covered?" by pointing to the benefit grid row, not by computing the member's actual out-of-pocket cost. Avoids the trap of building a benefits adjudicator.
- **README structure: reviewer on-ramp first, paper-mapping second, walkthrough third.** Reviewers who haven't read the ICM paper still get a working mental model; reviewers who have read it can quickly verify the layer mapping.

---

## Open Questions

### Resolved During Planning

- **Should `02_classify` have an explicit `out_of_scope` label or a separate fallback path?** Resolved: explicit label for "outside categories." A *distinct* "inside category, no KB match" path is handled at `03_route` (empty pointers) → `05_compose` needs-clarification branch. Two gaps, two paths (see Key Technical Decisions).
- **Should tone live in `rep_persona.md` or a separate `voice_guide.md`?** Resolved: separate `voice_guide.md` (see Key Technical Decisions).
- **How does the pipeline handle ambiguous / multi-intent questions without adding a stage?** Resolved: `01_intake` may emit `needs_clarification: true` when entities are missing for the question type; later stages pass through; `05_compose` produces a clarification output. Classify may still emit `secondary_intent` when two intents apply with full entities, but the primary ambiguity path is intake-level (see Key Technical Decisions).
- **How rich should the KB be?** Resolved: just enough to fully support the 5 example runs end-to-end. Resist "completeness" instinct (see origin Risks). Specifically: drop `cost_sharing_examples.md` (no consuming run); cap `pa_index.md` at Ozempic + MRI of spine (no plausibility padding).
- **What is the KB section ID naming scheme?** Resolved: `<CATEGORY>-<DOCTYPE>.<SUBNUM>` (see Key Technical Decisions).
- **Is `runs/` committed as fixtures or generated per demo?** Resolved: committed hand-authored fixtures. Reviewers may optionally re-run via copy-paste-save Claude Code workflow as verification.
- **What is the demo runtime model?** Resolved: read-only static workspace by default; copy-paste-save Claude Code re-run as optional verification (see Key Technical Decisions).
- **Where is each stage's I/O schema canonically specified?** Resolved: in the producing stage's `Outputs` section. Downstream `Inputs` sections cite the file path only.

### Deferred to Implementation

- **Exact wording of intent-classification rubric** in `02_classify/contract.md` — will refine after writing one or two example runs and seeing how the classifier behaves on real questions.
- **Whether the needs-clarification compose output should suggest a specific transfer target or just frame the question to ask the member** — calibrate after writing run #5 and (if added) an empty-pointers run.
- **Specific CARC/RARC codes to include in the denial-code table** — pick a small, diverse subset (e.g., 8–12 codes) once the claims example run is being authored. CO-197 is included (drives run #3); also include at least one code with a `cross_references` entry (to demonstrate the cross-cutting column).
- **Whether a 6th example run for `out_of_scope` should ship alongside the canonical 5** — judgment call after authoring the canonical 5; only add if scope permits and the run reads clearly.

---

## Output Structure

```
healthcare-customer-support-specialist/
├── README.md                            ← reviewer on-ramp
├── 00_workspace.md                      ← Layer 0: workspace identity
├── shared/                              ← Layer 1: routing + shared resources
│   ├── intent_taxonomy.md
│   ├── glossary.md
│   ├── rep_persona.md
│   └── voice_guide.md
├── 01_intake/
│   └── contract.md                      ← Layer 2: stage contracts
├── 02_classify/
│   └── contract.md
├── 03_route/
│   └── contract.md
├── 04_extract/
│   └── contract.md
├── 05_compose/
│   └── contract.md
├── reference/                           ← Layer 3: stable reference material
│   └── acme_kb/
│       ├── _index.md                    (catalog of every KB doc with section IDs; BEN-/CLM-/PA- scheme)
│       ├── benefits/
│       │   ├── benefit_grid.md          (SBC-shaped service table; BEN-1.x)
│       │   └── cost_sharing_terms.md    (copay/coinsurance/deductible defs; BEN-2.x)
│       ├── claims/
│       │   ├── denial_codes.md          (subset CARC/RARC table with cross_references column; CLM-1.x)
│       │   └── appeals_process.md       (CLM-2.x)
│       └── prior_auth/
│           ├── pa_index.md              (Ozempic + MRI of spine only; PA-IDX)
│           └── policies/
│               ├── ozempic.md           (PA-1.x)
│               └── mri_spine.md         (PA-2.x)
├── runs/                                ← Layer 4: per-question artifacts
│   ├── 20260510-001-mri-covered/
│   ├── 20260510-002-specialist-copay/
│   ├── 20260510-003-denial-co197/
│   ├── 20260510-004-ozempic-pa/
│   └── 20260510-005-mri-bill-ambiguous/
└── docs/
    ├── brainstorms/
    │   └── 2026-05-10-healthcare-cs-routing-requirements.md   (already exists)
    └── plans/
        └── 2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md  (this file)
```

This is a scope declaration, not a constraint — the implementer may adjust if a better layout emerges during build.

---

## High-Level Technical Design

> *This illustrates the intended shape and is directional guidance for review, not implementation specification. The implementing agent should treat it as context, not code to reproduce.*

```mermaid
flowchart LR
    Q[Member question<br/>as heard by rep] --> S1[01_intake<br/>normalize + extract entities]
    S1 --> S2[02_classify<br/>primary + optional secondary intent]
    S2 --> S3[03_route<br/>intent + entities → KB pointers]
    S3 --> S4[04_extract<br/>pull supporting passages]
    S4 --> S5[05_compose<br/>pointer + snippet + talk-track]
    S5 --> A[answer.md to rep]

    L1[shared/<br/>taxonomy · glossary · persona · voice] -.loaded by relevant stages.-> S1
    L1 -.-> S2
    L1 -.-> S3
    L1 -.-> S5
    L3[reference/acme_kb/<br/>benefits · claims · prior_auth] -.-> S3
    L3 -.-> S4

    classDef stage fill:#eef,stroke:#446
    classDef layer fill:#efe,stroke:#464
    class S1,S2,S3,S4,S5 stage
    class L1,L3 layer
```

**Reading the diagram:** the solid arrow is the pipeline's per-question control flow; the dashed arrows are Layer 1/3 reads. Each stage reads its predecessor's output file plus the specific shared/reference files its contract names — never the whole workspace.

**Example stage contract shape** (informal sketch — actual contracts are in U4):

```
# 02_classify — contract

## Purpose
Pick the single best primary intent label for the question structured by 01_intake.
May emit an optional secondary intent when two labels apply with full entities.
Passes through the needs_clarification flag from intake.

## Inputs
- runs/<run_id>/01_intake.md   (path only — schema is canonical in 01_intake's Outputs)
- shared/intent_taxonomy.md    (4 labels + disambiguation rules)
- shared/rep_persona.md        (audience context)

## Process
1. Read the structured question, entities, and needs_clarification flag.
2. Match against the taxonomy's per-label definition.
3. Emit best-guess primary_intent even when needs_clarification is true
   (downstream stages still need the shelf to surface).
4. If two labels apply roughly equally AND all needed entities are present,
   set secondary_intent.
5. Write rationale.

## Outputs
- runs/<run_id>/02_classify.md   with keys:
    primary_intent: benefits | claims | prior_auth | out_of_scope
    secondary_intent: (optional) one of the above
    rationale: free-form explanation
    needs_clarification: passed through from intake
    missing_entities: passed through from intake

## Failure modes
- No label clearly applies → primary_intent = out_of_scope, rationale explains.

## Invocation (Claude Code, paste into prompt)
Read 02_classify/contract.md, runs/<run_id>/01_intake.md, and shared/intent_taxonomy.md.
Produce runs/<run_id>/02_classify.md per the contract.
```

This is the *shape*. The actual contract files are produced by U4. Note that `Inputs` cites `01_intake.md` by path only — the schema for that file lives in `01_intake/contract.md`'s `Outputs` section (the schema-canonical rule).

---

## Implementation Units

- [ ] U1. **Initialize workspace skeleton + Layer 0 identity**

**Goal:** Stand up the directory tree and the single Layer 0 identity document. `00_workspace.md` is the canonical home for workspace-wide conventions (run-artifact naming, the `00_question.md` per-run input format, the voice/persona split rationale). The foundation every other unit depends on.

**Requirements:** R1, R2

**Dependencies:** None

**Files:**
- Create: `00_workspace.md`
- Create: `runs/.keep`
- Create: stage directory placeholders: `01_intake/`, `02_classify/`, `03_route/`, `04_extract/`, `05_compose/` (each with a temporary `.keep` until U4 fills them)
- Create: `shared/.keep`, `reference/acme_kb/.keep`, `reference/acme_kb/benefits/.keep`, `reference/acme_kb/claims/.keep`, `reference/acme_kb/prior_auth/policies/.keep`

**Approach:**
- `00_workspace.md` is the canonical reviewer on-ramp and conventions hub (≈ 1–2 pages). It contains:
  1. **Workspace identity**: name, purpose, rep-facing-only audience, fictional plan disclosure.
  2. **The 5 ICM layers mapped to this workspace's directories** with one example file per layer.
  3. **Per-run conventions**: run-ID format `runs/YYYYMMDD-NNN-<short-slug>/`; per-stage output filenames (`00_question.md`, `01_intake.md`, `02_classify.md`, `03_route.md`, `04_extract.md`, `05_compose-answer.md`); append-only rule (stages never edit prior outputs). Note the `05_compose-answer.md` naming asymmetry (final answer vs intermediate artifacts).
  4. **`00_question.md` format**: a plain markdown file with a single H1 (`# Question`), the verbatim member question as a paragraph, and optionally a leading `> Context:` blockquote naming what the rep already knows (member's name, plan tier, claim ID, etc.). No frontmatter, no schema; the rep writes free-text. `01_intake` is responsible for structuring it.
  5. **Voice/persona split rationale**: two sentences explaining why `shared/rep_persona.md` and `shared/voice_guide.md` are separate files (ICM "load only what each stage needs"; persona used by 02/03/05, voice only by 05). Pre-empts the "why two files?" reviewer question.
  6. **Where to read first**: a 3-file on-ramp for time-constrained reviewers.
- `.keep` files are placeholders until later units replace them with real content; they keep the directory structure committable.

**Patterns to follow:**
- ICM paper § "Five-layer context hierarchy" — `00_workspace.md` should make each layer visually identifiable.
- ICM paper § "Layer 0: Workspace identity" — Layer 0 is the canonical home for workspace-wide conventions; do not split into a sibling `runs/README.md`.

**Test scenarios:**
- Happy path: after U1, running `tree -L 3` shows every directory from the Output Structure tree (minus content files added in later units).
- Happy path: reading `00_workspace.md` alone tells a reviewer (a) what the system does, (b) where each ICM layer lives, (c) what `00_question.md` should contain, (d) which file to read next. Covers R2.
- Edge case: the `00_question.md` format spec is concrete enough that two people would format the same member question identically (e.g., does it include the optional context blockquote or not).
- Edge case: the voice/persona split rationale section is ≤ 3 sentences — long enough to answer the question, short enough that reviewers don't get lost in design justification.

**Verification:**
- Directory tree matches Output Structure section above.
- `00_workspace.md` is ≤ 2 pages and contains all six numbered sub-sections listed under Approach.
- No `runs/README.md` exists (conventions live in `00_workspace.md`).

---

- [ ] U2. **Author shared/ (Layer 1) resources**

**Goal:** Author the four files in `shared/` that downstream stages load: the intent taxonomy, glossary, rep persona, and voice guide.

**Requirements:** R1, R3, R8

**Dependencies:** U1

**Files:**
- Create: `shared/intent_taxonomy.md`
- Create: `shared/glossary.md`
- Create: `shared/rep_persona.md`
- Create: `shared/voice_guide.md`

**Approach:**
- `intent_taxonomy.md`: four labels (`benefits`, `claims`, `prior_auth`, `out_of_scope`), each with a one-sentence definition, 3–5 example questions, the KB sub-tree it routes into, and a disambiguation note ("if both X and Y apply, prefer X because…"). Includes the multi-intent rule: classifier may emit `secondary_intent` when two labels apply with full entities present. Also includes a short paragraph distinguishing the two "gap" cases: (a) `out_of_scope` = question is outside the three configured categories entirely; (b) entity-missing within a valid category is NOT an out_of_scope case — `01_intake` flags `needs_clarification` and the chain produces a clarification output (not handled by the classifier).
- `glossary.md`: short. Terms used by stage contracts and KB content — SBC, EOC, copay, coinsurance, deductible, OOP max, formulary, PA, CPT/HCPCS, CARC, RARC, in-network, out-of-network. One-line definitions.
- `rep_persona.md`: who the rep is (early-tenure call-center agent, has KB access, has authority to answer benefits questions but defers complex claims/PA to specialists), what they need from the system (location + passage + neutral phrasing), what they don't (legal advice, medical advice, anything that speaks for the member).
- `voice_guide.md`: constraints for the talk-track produced by `05_compose`. Two parts:
  - **Tone constraints**: plain English, neutral, no recommendations, no "you should…", short (≤ 4 sentences), references the KB section as the authority.
  - **Three substantive guards against paraphrase-induced misrepresentation** (each with at least one "do" and one "don't" worked example):
    1. **Preserve conditional clauses verbatim.** If the KB row says "after deductible" or "after step therapy," the talk-track must include the same condition. *Don't*: "Yes, MRIs are covered — there's a $300 copay." *Do*: "Yes, MRIs are covered. After meeting the deductible, the copay is $300."
    2. **Name the network qualifier explicitly** when the benefit grid has in-network and out-of-network columns and member network status is unknown. *Don't*: "The specialist copay is $50." *Do*: "For in-network specialists, the copay is $50. For out-of-network, it would be different — should I look that up too?"
    3. **Name the criteria gate for PA answers** when the PA policy specifies criteria (step therapy, BMI, diagnostic requirements). *Don't*: "Yes, Ozempic requires prior auth." *Do*: "Yes, Ozempic requires prior auth. The prescriber will need to document [paraphrase of criteria from the policy file]."
  - Closes with a one-paragraph note on the `needs_clarification` compose output (when `01_intake` flagged missing entities or `03_route` returned empty pointers): the talk-track names the specific information the rep needs to ask the member for, rather than guessing.
- Directly mitigates origin Risk "talk-track drifts toward sounding like advice" AND the paraphrase-misrepresentation gap surfaced during plan deepening.

**Patterns to follow:**
- ICM paper § "Layer 1: Task routing and shared resources" — each file is single-purpose and loaded only by stages that need it.

**Test scenarios:**
- Happy path: `intent_taxonomy.md` covers every example question listed in the origin doc's Categories table cleanly under exactly one primary label.
- Happy path: `voice_guide.md` examples include at least one "do" and one "don't" phrasing, with the don't being a plausible failure mode (advice-sounding language).
- Edge case: `intent_taxonomy.md`'s disambiguation guidance correctly handles the ambiguous example run question ("I got a bill for an MRI that I thought was covered") — the rule should point to `claims` as primary with `benefits` secondary, or vice versa, deterministically.
- Edge case: `out_of_scope` definition includes at least 2 example questions (e.g., "Can I add my dependent?" → eligibility, out of scope) so the classifier has reference points.

**Verification:**
- All four files compile cleanly; no broken cross-references to KB sections (those land in U3) or stages (U4).
- `voice_guide.md` constraints are concrete enough that a reviewer can score a sample talk-track pass/fail.

---

- [ ] U3. **Author Acme KB content (Layer 3 reference material)**

**Goal:** Hand-author the fictional plan KB across benefits, claims, and prior auth — sized to exactly what the 5 example runs need.

**Requirements:** R3, R5, R7

**Dependencies:** U1

**Files:**
- Create: `reference/acme_kb/_index.md` — catalog of every KB document with stable section IDs following the `<CATEGORY>-<DOCTYPE>.<SUBNUM>` scheme (e.g., `BEN-1.0`, `CLM-2.3`, `PA-1.4`, `PA-IDX`).
- Create: `reference/acme_kb/benefits/benefit_grid.md`
- Create: `reference/acme_kb/benefits/cost_sharing_terms.md`
- Create: `reference/acme_kb/claims/denial_codes.md`
- Create: `reference/acme_kb/claims/appeals_process.md`
- Create: `reference/acme_kb/prior_auth/pa_index.md`
- Create: `reference/acme_kb/prior_auth/policies/ozempic.md`
- Create: `reference/acme_kb/prior_auth/policies/mri_spine.md`

**Approach:**
- Acme Health Plan is a fictional **PPO commercial plan**. Document this once in `_index.md` so reviewers don't search for non-existent Medicare specifics.
- **Section ID scheme**: `<CATEGORY>-<DOCTYPE>.<SUBNUM>` (KTD). Examples: `BEN-1.0` = Acme Benefits Grid §1.0; `BEN-2.1` = Cost-Sharing Terms §2.1; `CLM-1.x` = denial code rows (one ID per code, e.g., `CLM-1.CO-197`); `CLM-2.x` = appeals process sections; `PA-IDX` = the PA index master table; `PA-1.x` = Ozempic policy sub-sections; `PA-2.x` = MRI-spine policy sub-sections. Every KB file begins with its section ID(s). `_index.md` is the single source of truth.
- `benefit_grid.md`: a service-by-service table — primary care visit, specialist visit, urgent care, ER, inpatient admission, outpatient surgery, advanced imaging (MRI/CT), preventive care, lab, physical therapy. Each row has in-network and out-of-network cost share, plus a "notes" column for PA references. Modeled on the CMS SBC template.
- `cost_sharing_terms.md`: definitions for the cost-share terms that appear in the grid (copay, coinsurance, deductible, OOP max, allowed amount). Plain English; one paragraph each.
- `denial_codes.md`: subset of the public CARC/RARC list — 8–12 codes spanning common categories (CO-45 "charge exceeds fee schedule", CO-197 "precertification absent", PR-1 "deductible amount", OA-23 "primary payer adjustment", etc.). Each row has columns: `code | name | plain-English explanation | what the rep should do next | cross_references`. The `cross_references` column lists relevant section IDs from other KB sub-trees when a complete answer needs them — e.g., the CO-197 row references `PA-IDX` (was PA required?) and `CLM-2.0` (appeals process). Most rows will have empty `cross_references`; CO-197 is the marquee cross-cutting example. CO-197 is on the list (drives example run 3). Include at least one other code with `cross_references` populated so the column doesn't appear special-cased.
- `appeals_process.md`: standard appeals language paraphrased from CMS guidance — internal appeal, external review, timelines.
- `pa_index.md`: master table keyed by both drug name and CPT/HCPCS code. Includes **only Ozempic and MRI of spine** — the two entries that feed example runs. No plausibility padding (drops earlier suggestion of Humira/Wegovy/MRI brain/knee arthroscopy/bariatric surgery/sleep study; those would violate the "sized to exactly what runs need" cap). If `pa_index.md` reads as too sparse for reviewer credibility, that's a signal to add a 6th example run rather than to add unused entries.
- `policies/ozempic.md`: PA criteria document — indication, required diagnostic confirmation, step-therapy requirements, prescriber type, review timeline. Modeled on real public payer PA policy structure.
- `policies/mri_spine.md`: parallel structure for the procedure side.

**Patterns to follow:**
- CMS SBC template structure for `benefit_grid.md`.
- Public CARC/RARC code list format for `denial_codes.md`.
- Real-payer PA policy index conventions (drug + CPT keyed, criteria broken into indication / requirements / duration).

**Test scenarios:**
- Happy path: every one of the 5 example-run questions can be answered fully from the authored KB content (no "I would also need to consult…" gaps). Covers R5.
- Happy path: Acme is identified as a PPO commercial plan in `_index.md` and that constraint is consistent across all KB files (no Medicare-specific language).
- Edge case: every section ID in `_index.md` follows the `<CATEGORY>-<DOCTYPE>.<SUBNUM>` scheme; every KB file's content begins with its section ID(s).
- Edge case: `denial_codes.md` includes CO-197 (covers example run 3) with populated `cross_references` (e.g., `PA-IDX`, `CLM-2.0`). At least one other code in the table also has `cross_references` populated so the column reads as a general feature, not a CO-197 special case.
- Edge case: `pa_index.md` includes Ozempic with a note clarifying that PA decisions for covered dependents follow the same criteria as for the member; run 4's "for my husband" phrasing is handled without dragging eligibility (an out-of-scope category) into the answer.
- Edge case: no orphan KB files — every authored file is cited by at least one of the 5 example runs (subtraction test: if a file isn't cited, drop it).

**Verification:**
- Every section ID referenced in U5 example runs resolves to a real file.
- No KB file copies verbatim text from a proprietary payer source.
- The KB is small enough to read end-to-end in one sitting (≤ 30 minutes total).

---

- [ ] U4. **Write Layer 2 stage contracts (01_intake → 05_compose)**

**Goal:** Author one `contract.md` per stage, each following the 6-section schema, each ending with a Claude Code invocation snippet a reviewer can paste.

**Requirements:** R1, R4, R6, R9

**Dependencies:** U1, U2 (taxonomy/persona/voice referenced from contracts), U3 (KB index referenced from route/extract)

**Files:**
- Create: `01_intake/contract.md`
- Create: `02_classify/contract.md`
- Create: `03_route/contract.md`
- Create: `04_extract/contract.md`
- Create: `05_compose/contract.md`

**Approach:**

Each contract uses the same 6-section schema for cross-stage readability:

| Section | Content |
|---|---|
| Purpose | One-sentence job statement |
| Inputs | Repo-relative file paths the stage reads (path only — schema is canonical in the producing stage's `Outputs` section) |
| Process | Numbered steps the agent should follow |
| Outputs | The single output file this stage writes (under `runs/<run_id>/`) and its full schema. This is the canonical I/O contract that downstream stages consume. |
| Failure modes | Defined escape hatches (e.g., "if X then write Y") |
| Invocation | A ready-to-paste Claude Code prompt that names the inputs and output by path |

The schema-canonical rule (KTD): downstream stages cite the file path under `Inputs` but never restate the schema. The producing stage's `Outputs` section is the single source of truth. This eliminates the silent-drift failure mode where N's output changes and N+1's `Inputs` schema isn't updated.

Per-stage notes:

- **`01_intake/contract.md`**: Input is `00_question.md` (the rep types the member's question into this file at the start of each run; format spec in `00_workspace.md`). Output `01_intake.md` has: cleaned question text; extracted entities (drug names, CPT/HCPCS codes, denial codes, dates, member-relationship references like "my husband"); a one-line "what the rep wants to know" restatement; **`needs_clarification: true|false`** — set true when the question's intent is recognizable but key entities to discriminate within that intent are missing (e.g., "I got a bill for my MRI" — no denial code, no claim ID); **`missing_entities`** — list of what's missing, populated when `needs_clarification` is true. Loads `shared/glossary.md`. Failure modes: if the question is empty or non-English, write a stub with `error: empty_input` and stop. `needs_clarification` is not a failure mode — it's a defined positive output that downstream stages handle.
- **`02_classify/contract.md`**: Inputs are `01_intake.md`, `shared/intent_taxonomy.md`, `shared/rep_persona.md`. Output `02_classify.md` has: `primary_intent` ∈ {`benefits`, `claims`, `prior_auth`, `out_of_scope`}; optional `secondary_intent`; `rationale`; **pass-through** `needs_clarification` from intake. If `needs_clarification` is true, classify still emits its best-guess primary intent (so downstream stages have context to surface in the clarification output) but the downstream chain will short-circuit at compose. Failure mode: if no label fits, `primary_intent = out_of_scope`.
- **`03_route/contract.md`**: Inputs are `02_classify.md`, `shared/rep_persona.md`, and `reference/acme_kb/_index.md` (the catalog — not the full KB). Output `03_route.md` has: `pointers` (a list of section IDs with a short rationale per pointer — possibly empty); pass-through `needs_clarification`; pass-through `secondary_intent` if present. **Two distinct empty-output cases**: (a) `primary_intent = out_of_scope` → pointers always empty; rationale names that the question is outside configured categories. (b) `primary_intent` is valid but no KB section matches the entities (e.g., a denial code not in the table) → pointers empty; rationale names what was searched and didn't match. Both cases route to compose's needs-clarification branch but produce different rep-facing language.
- **`04_extract/contract.md`**: Inputs are `03_route.md`, `reference/acme_kb/_index.md` (for ID-to-path resolution), and the specific KB files resolved from the index. Output `04_extract.md` has: each pointer (section ID + resolved file path + quoted passage). **Resolution is at extract time, not route time**: `03_route` emits only section IDs; `04_extract` reads `_index.md` to resolve IDs to current file paths. So renaming a KB file requires updating only `_index.md`, not every committed run's `03_route.md`. When a denial code row's `cross_references` are populated, extract also pulls quoted passages from the cross-referenced section IDs. Failure modes: if `pointers` is empty (from route's two empty cases), write an empty extract with `reason` pass-through and continue. If a pointer ID doesn't resolve via `_index.md`, log it and continue with the remaining pointers (drift signal — fix `_index.md` or fix the upstream pointer).
- **`05_compose/contract.md`**: Inputs are `04_extract.md`, `shared/rep_persona.md`, `shared/voice_guide.md`, and pass-through fields from earlier stages (`needs_clarification`, `secondary_intent`, `primary_intent`). Output `05_compose-answer.md` has the three sections from the origin doc's Output contract:
  - **Where to look** (KB section ID + resolved file path),
  - **What it says** (verbatim quote),
  - **Suggested phrasing** (talk-track per `voice_guide.md` constraints, including the three substantive guards: preserve conditionals, name network qualifier, name criteria gate).

  **Three branches**:
  1. **Normal**: extract has pointers and content. Produce the three sections normally. If `cross_references` were populated in the extracted denial code row, surface them as a "You may also want to check…" callout.
  2. **Out-of-scope** (`primary_intent = out_of_scope`): no pointer/snippet sections. Talk-track acknowledges the question is outside the categories the demo covers and suggests a warm transfer.
  3. **Needs-clarification** (`needs_clarification: true` from intake, or route returned empty pointers in case (b)): no pointer/snippet sections. Talk-track names the specific information the rep should ask the member for (e.g., "Could you read me the denial code from the EOB? It starts with CO-, PR-, or OA-"), drawing on intake's `missing_entities` list when available.

**Patterns to follow:**
- ICM paper § "Layer 2: stage-specific contracts" — single-job-per-stage, plain-text contracts, agents load only what their contract names.

**Test scenarios:**
- Happy path: each contract follows the 6-section schema identically; reviewers can compare them side-by-side.
- Happy path: the `Inputs` section of each contract lists *only* the files that stage actually needs and cites them by path (never restating the upstream schema). Covers R1, R2.
- Happy path: every `Invocation` block names files by repo-relative path and is paste-ready into Claude Code.
- Edge case: `01_intake` contract's `Outputs` schema defines `needs_clarification` and `missing_entities` as first-class fields with examples; downstream `Inputs` sections cite `01_intake.md` by path only (no schema restating).
- Edge case: `02_classify` invocation handles the `secondary_intent` case in its prompt text, not as an afterthought. Pass-through of `needs_clarification` is explicit.
- Edge case: `03_route`'s two distinct empty-pointers cases (out-of-scope vs no-KB-match) are both defined in the contract with separate rationale phrasing, so `05_compose` can distinguish them.
- Edge case: `04_extract`'s `_index.md` resolution flow is documented as a numbered step in `Process`. The contract specifies that pointer IDs travel through stages while file paths are resolved at extract time.
- Edge case: `04_extract`'s contract specifies *verbatim* quoting — the talk-track is the only place compose may paraphrase, subject to the voice_guide's three substantive guards.
- Edge case: `05_compose`'s three branches (normal / out-of-scope / needs-clarification) each have a worked example output snippet in the contract. Covers R8, R9.
- Edge case: a denial-code row with populated `cross_references` produces a compose output with a "You may also want to check…" callout that lists each cross-referenced section ID with its quoted passage.
- Integration: re-running any stage's invocation against the prior stage's saved output produces an output that conforms to the producing stage's `Outputs` schema (the schema-canonical rule). Exact phrasing may vary (LLM determinism is not enforced); structure must match.

**Verification:**
- All 5 contracts are roughly the same length (suggests consistency; large variance is a smell).
- Every input path named in every contract resolves to a real file (no dead references after U2 and U3 land).
- A reviewer can step the pipeline manually by pasting invocations 01 → 05 in order, with no extra context.

---

- [ ] U5. **Produce 5 fully-worked example runs**

**Goal:** Walk the pipeline once per example and capture every intermediate stage output as a markdown file under the run directory. The runs are both the demo *and* the implicit test suite for U2–U4.

**Requirements:** R3, R4, R5, R9

**Dependencies:** U2, U3, U4

**Files:**
- Create: `runs/20260510-001-mri-covered/00_question.md` + `01_intake.md` + `02_classify.md` + `03_route.md` + `04_extract.md` + `05_compose-answer.md`
- Create: `runs/20260510-002-specialist-copay/` (same six files)
- Create: `runs/20260510-003-denial-co197/` (same six files)
- Create: `runs/20260510-004-ozempic-pa/` (same six files)
- Create: `runs/20260510-005-mri-bill-ambiguous/` (same six files)

**Approach:**

Each run begins with `00_question.md` containing exactly the rep's typed question, then each subsequent stage file is what running that stage's invocation against the prior outputs should produce. Author them by hand for the demo so they're cleanly readable; reviewers may re-run them via Claude Code as a verification step.

The 5 runs and what each demonstrates:

| # | Question | Category | What it demonstrates |
|---|---|---|---|
| 001 | "Is my MRI covered?" | benefits | Baseline benefits routing → benefit_grid lookup. The cleanest happy path. Talk-track exercises the voice_guide's "preserve conditional clauses" guard ("…after deductible…"). |
| 002 | "What's the copay for seeing a specialist?" | benefits | Same category, different KB cell. Shows route discriminates within a category. Talk-track exercises the "name the network qualifier" guard (in-network vs out-of-network). |
| 003 | "Why was my claim denied with code CO-197?" | claims | Entity extraction (denial code) → code-table lookup → guidance column. **Cross-cutting demo**: the CO-197 row has populated `cross_references`; `04_extract` pulls quoted passages from `PA-IDX` and `CLM-2.0` in addition to the CO-197 row; `05_compose` surfaces them as a "You may also want to check…" callout. Different KB shape + cross-reference column shines. |
| 004 | "Does Ozempic need prior auth for my husband?" | prior_auth | Drug-name entity → pa_index → policy file. Yet another KB shape. Member-relationship entity ("my husband") flows through intake; pa_index's covered-dependent note keeps the answer in-bounds without dragging in eligibility. Talk-track exercises the "name the criteria gate" guard ("the prescriber will need to document …"). |
| 005 | "I got a bill for an MRI that I thought was covered." | claims (best-guess) — **needs-clarification path** | `01_intake` flags `needs_clarification: true` with `missing_entities: [denial code or claim ID]`. Classify still emits `primary_intent: claims` as best guess (so the talk-track can name the right shelf), but the chain short-circuits at compose. `05_compose` produces the needs-clarification branch: "I'd like to help with that. Could you read me the denial code from the EOB? It starts with letters like CO-, PR-, or OA-. Once I have that, I can look up the specific reason." Covers R9. Strictly stronger than the original dual-pointer plan — this is the clinically honest answer. |

Optionally also covers `out_of_scope` (e.g., "Can I add my dependent?") via a 6th run if scope permits; the 5-run set is the contract. If the workspace ships with only 5, the `out_of_scope` compose branch is covered by reading `05_compose/contract.md`'s third branch directly.

**Patterns to follow:**
- ICM paper § "every output becomes an editable file" — each stage file in the run is independently readable.

**Test scenarios:**
- Happy path: for each of runs 001–004, the `05_compose-answer.md` contains a real `Where to look` pointer (section ID + resolved file path via `_index.md`) that resolves to a real KB file written in U3. Covers R5.
- Happy path: run 003's `04_extract.md` includes the CO-197 row PLUS quoted passages from each cross-referenced section ID (`PA-IDX`, `CLM-2.0`). Run 003's `05_compose-answer.md` includes a "You may also want to check…" callout listing those cross-references. Covers the cross-cutting design decision.
- Happy path: run 005's `01_intake.md` sets `needs_clarification: true` with `missing_entities: [denial code or claim ID]`; stages 02/03 pass it through; `04_extract.md` is empty with `reason` populated; `05_compose-answer.md` is the needs-clarification branch — no `Where to look` / `What it says` sections, only `Suggested phrasing` that asks the member for the missing entity. Covers R9.
- Edge case: run 004's `01_intake.md` captures the member-relationship entity ("my husband"); subsequent stages do not let that entity affect the KB pointer (the PA question is about the drug, not the relationship). Talk-track does not require an eligibility check (eligibility is an excluded category).
- Edge case: every `Suggested phrasing` block in every run passes the `voice_guide.md` rubric — tone constraints (no "you should…", ≤ 4 sentences) AND the three substantive guards (preserve conditionals where the KB has them, name network qualifier where the grid has both columns, name criteria gate for PA answers).
- Edge case: every pointer in every run's compose output is rendered as both section ID and resolved file path; deleting `_index.md` and re-running `04_extract` would fail with a clear error rather than silently regenerating wrong paths.
- Integration: re-running any stage's invocation against the prior stage's saved output produces output that *conforms to the producing stage's `Outputs` schema*. Exact phrasing may vary (LLM is not deterministic); structure and field presence must match. This is a structural conformance test, not an equivalence test.

**Verification:**
- All 5 runs are present with all 6 files each (`00_question.md` through `05_compose-answer.md`).
- Every section ID in every `05_compose-answer.md` resolves through `_index.md` to an existing KB file.
- Run #3 demonstrates a populated `cross_references` callout that a healthcare-savvy reviewer would agree is the right additional context.
- Run #5 reads as the clinically honest answer (asks the member for the denial code), not a hand-wave or dual-pointer fudge.

---

- [ ] U6. **Write reviewer-facing README.md**

**Goal:** Produce the project's front door — the document that orients a reviewer who may or may not have read the ICM paper.

**Requirements:** R1, R2, R5

**Dependencies:** U1, U2, U3, U4, U5

**Files:**
- Create: `README.md`

**Approach:**

README structure (top-down):
1. **One-line elevator** — "An ICM workspace that routes plain-English member questions to the right section of a health-plan KB, with a quoted passage and draft talk-track for the customer service rep."
2. **What you're looking at** — 3-sentence framing: portfolio piece, ICM methodology applied to a healthcare CS routing problem, single fictional plan.
3. **Reviewer on-ramp** — "If you have 5 minutes, read these three files in order: `00_workspace.md`, `runs/20260510-001-mri-covered/05_compose-answer.md`, `02_classify/contract.md`." Three files that together explain the system to someone who's never seen it.
4. **Mapping to the ICM paper** — small table: each of the 5 ICM context layers, the directory in this workspace that hosts it, one example file in that directory. Lets paper-readers verify the layer mapping at a glance.
5. **Pipeline walkthrough** — short prose explaining the 5 stages and a re-rendering of the mermaid diagram from the plan.
6. **How to step the pipeline manually** — explicitly framed as an *optional verification path*, not the primary demo. Default mode: read the workspace as a static artifact. Verification mode: paste a stage's `Invocation` block into Claude Code, capture the model's output, save it to the run directory, and diff against the committed fixture. The committed `runs/` artifacts are hand-authored fixtures demonstrating what the pipeline should produce.
7. **Non-goals** — short list paraphrased from the origin doc's Non-goals, so reviewers don't ding what was intentionally out of scope.
8. **Sources & provenance** — ICM paper citation, public-domain sources for KB structure (CMS SBC template, CARC/RARC list, etc.), explicit "no proprietary content" note.

**Patterns to follow:**
- README should be readable end-to-end in ≤ 10 minutes by someone with healthcare-CS context but no ICM background. Covers R2.

**Test scenarios:**
- Happy path: a reviewer who reads only the README + the three on-ramp files can articulate (a) what the system does, (b) why it's structured this way, (c) where to look for the most interesting parts. Covers R2.
- Happy path: the ICM-layer mapping table is correct — every layer name in the paper maps to a real directory.
- Edge case: README explicitly addresses "where is the code?" — answer: there isn't any; the workspace *is* the system, runnable via Claude Code.
- Edge case: README's Non-goals section matches the origin doc's Non-goals section (no scope drift between the two documents).

**Verification:**
- A reviewer unfamiliar with the project can navigate to any of the 5 example runs from the README in two clicks.
- README + `00_workspace.md` together cover the same ground without either being redundant.

---

## System-Wide Impact

- **Interaction graph:** The pipeline is strictly linear (01 → 02 → 03 → 04 → 05). No middleware, callbacks, or observers. Each stage reads its predecessor's output file (by path; schema lives in the predecessor's `Outputs` section) plus the specific Layer 1/3 files its contract names. The "interaction graph" reviewers care about is the cross-reference graph between stage contracts and `shared/` / `reference/` files — keep it explicit and minimal.
- **Error propagation:** Stage failures don't crash the pipeline; each stage has a defined failure-mode output. Three defined "non-happy-path" flows: (a) `out_of_scope` — classify catches; compose's out-of-scope branch produces a transfer suggestion; (b) `needs_clarification` from intake — passes through all stages; compose's needs-clarification branch produces a "ask the member for X" output; (c) empty pointers from route (covered category, no KB match) — also routes to compose's needs-clarification branch with different phrasing. These three paths are first-class outputs, not error states.
- **State lifecycle risks:** Runs are append-only, no cleanup, no shared mutable state. Cross-reference integrity hinges on `_index.md` being authoritative AND being resolved at extract time (not route time). This is enforced by `03_route` emitting section IDs only and `04_extract` performing ID-to-path resolution via `_index.md`. KB file renames update `_index.md` only and leave committed runs intact; section-ID renames are the only edit that invalidates committed runs and require a one-time update sweep across runs.
- **API surface parity:** N/A — no external API.
- **Integration coverage:** The 5 example runs are the integration coverage. They verify that the full chain (intake → classify → route → extract → compose) produces a sensible answer for each KB shape AND for each of the three non-happy-path flows (run #5 covers needs-clarification; the out_of_scope branch is covered by reading `05_compose/contract.md` directly or, optionally, by a 6th run). Unit-level mocks aren't meaningful here because the units are markdown files, not code.
- **Unchanged invariants:** The workspace's "shape" is the deliverable; later expansions (a second category, a kb_ingestion pipeline) must not require restructuring Layers 0/1/2 or changing the 6-section contract schema. The schema-canonical rule (single source of truth in producing stage's `Outputs`) is invariant: new stages added later must follow it.

---

## Risks & Dependencies

| Risk | Mitigation |
|------|------------|
| **KB authoring scope creep** — the 3 categories tempt "complete" coverage; risk is spending days on benefits content when 5 example runs need a single page. | Hard cap: each category's content is sized to support its example runs and nothing else. Subtraction-test verification (U3): if a KB file isn't cited by at least one example run, drop it. `cost_sharing_examples.md` already dropped; `pa_index.md` already capped at Ozempic + MRI of spine. |
| **Talk-track misrepresents the KB** even when voice-compliant (paraphrase drops "after deductible" / silently picks in-network / omits PA criteria) | `voice_guide.md` enforces three substantive guards (preserve conditional clauses, name network qualifier, name criteria gate) on top of tone constraints. Each guard ships with a "do" and a "don't" worked example. The example runs (001, 002, 004) are designed to exercise each guard. Deferred `06_critique/` stage would catch residual cases; acknowledged limit for this round. |
| **Cross-reference rot between contracts, KB, and example runs** as files are edited | `_index.md` is single source of truth for section IDs. `03_route` emits section IDs only; `04_extract` resolves IDs to file paths at extract time via `_index.md`. Renaming a KB file requires updating only `_index.md`. Renaming a section ID requires a one-time sweep across committed runs — flagged in U5 as a known maintenance cost. |
| **Reviewers discount realism of a synthetic KB** | Provenance is cited in `_index.md` and the README: structure follows real public templates (SBC, CARC/RARC, public PA policy indices). No verbatim copying from proprietary sources, but the *shape* is real. Run #3's cross_references column demonstrates that the KB design accommodates cross-cutting denial codes (a healthcare-savvy reviewer's likely first probe). |
| **Ambiguous-question run reads as a hand-wave** | Run #5 now uses the `needs_clarification` path: intake flags missing entities; compose asks the rep to get the denial code from the member. This is the clinically honest answer (replaces the earlier dual-pointer design, which surfaced as a hand-wave during plan review). |
| **CO-197 (cross-cutting denial code) produces a thin answer** because single-intent routing can't pull PA + benefits context | `denial_codes.md` adds a `cross_references` column; CO-197's row references `PA-IDX` and `CLM-2.0`; `04_extract` pulls those passages; `05_compose` surfaces them as a "You may also want to check…" callout. Single-intent routing preserved; cross-cutting answers earned through KB schema, not pipeline branching. |
| **Reviewers without Claude Code can't "run" the demo** | The workspace is designed to be readable as a static artifact (default mode per KTD). README explicitly addresses this: "Read it; the pipeline is the folder structure." Optional copy-paste-save re-run via Claude Code is documented as a verification path, not the primary demo. |

---

## Documentation / Operational Notes

- **Origin document:** [docs/brainstorms/2026-05-10-healthcare-cs-routing-requirements.md](../brainstorms/2026-05-10-healthcare-cs-routing-requirements.md)
- **No runtime deployment, monitoring, or rollout** — this is a static workspace.
- **Suggested future docs** (out of scope this round): `docs/solutions/icm-workspace-patterns.md` if patterns from this build prove reusable; an ADR if the workspace evolves to support a second payer.
- **Licensing:** all referenced source material is US-government public domain (CMS, HealthCare.gov) or publicly-published payer templates referenced for structure only. Workspace itself can ship under any license the owner prefers (likely MIT for a portfolio piece).

---

## Sources & References

- **Origin document:** docs/brainstorms/2026-05-10-healthcare-cs-routing-requirements.md
- **ICM paper:** arXiv:2603.16021v2 — "Interpretable Context Methodology" (Singer 2026)
- **CMS SBC template:** public domain; structure source for `reference/acme_kb/benefits/benefit_grid.md`
- **CARC/RARC code list:** washingtonpublishing.com (public); structure + subset source for `reference/acme_kb/claims/denial_codes.md`
- **CMS Medicare Managed Care Manual Ch. 4:** public domain; structural source for PA policy criteria language
- **HealthCare.gov FAQs:** public domain; tone/voice source for plain-English explanations
