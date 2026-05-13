# Workspace identity — Healthcare Customer Support Specialist

**What this is.** An ICM (Interpretable Context Methodology) workspace that routes plain-English health-plan member questions — as heard by a customer service representative — to the right section of a knowledge base, with a quoted supporting passage and a draft talk-track for the rep.

**Who this is for.** The CS representative, not the member. The rep stays in the loop as the final authority before anything is said to the member. The system never speaks to the member.

**Plan.** Acme Health Plan — a fictional PPO commercial health plan. The KB structure mirrors real public templates (CMS SBC, public CARC/RARC code list, public payer PA-policy indices) so the workspace reads as credible to healthcare-savvy reviewers, but no proprietary content is copied.

**Methodology.** ICM (Singer 2026, arXiv:2603.16021v2). Filesystem-as-control-architecture; numbered stage folders; plain-text markdown contracts; five-layer context hierarchy.

---

## ICM layers in this workspace

The five-layer mapping (Layer 0 workspace identity → Layer 4 per-run artifacts) is documented in the README's **Mapping to the ICM paper** section. This file is Layer 0; everything below assumes the rest of that mapping.

The pipeline is strictly linear: `01_intake → 02_classify → 03_route → 04_extract → 05_compose`. Every stage reads its predecessor's output file plus the specific Layer 1/3 files its contract names — never the whole workspace.

---

## Per-run conventions

**Run-ID format.** `runs/YYYYMMDD-NNN-<short-slug>/` — e.g., `runs/20260510-001-mri-covered/`. `NNN` is a zero-padded sequence number scoped to the date.

**Per-stage output filenames.** Each stage writes exactly one markdown file into the run directory:

| File | Producer | Schema canonical location |
|---|---|---|
| `00_question.md` | Rep (human) | This document, "00_question.md format" below |
| `01_intake.md` | `01_intake` stage | `01_intake/contract.md` — Outputs |
| `02_classify.md` | `02_classify` stage | `02_classify/contract.md` — Outputs |
| `03_route.md` | `03_route` stage | `03_route/contract.md` — Outputs |
| `04_extract.md` | `04_extract` stage | `04_extract/contract.md` — Outputs |
| `05_compose-answer.md` | `05_compose` stage | `05_compose/contract.md` — Outputs |
| `_audit.md` | `AGENTS.md` auto-flow (when used) | `AGENTS.md` — Step 4 |

**Naming asymmetry.** Stage 05's output is `05_compose-answer.md` (not `05_compose.md`) — this is the final rep-facing answer, not just another intermediate artifact. The name flags it. Expect this asymmetry; do not "normalize" it.

**Append-only rule.** Each stage writes its own output file and never edits a prior stage's file. To re-run a stage, replace only that stage's file; downstream stages re-execute from the corrected output.

**Schema-canonical rule.** Each stage's output schema is defined *exactly once*, in that stage's `contract.md` `Outputs` section. Downstream stages cite the file by path (e.g., "reads `runs/<run_id>/02_classify.md`") and never restate the schema. Single source of truth.

---

## `00_question.md` format

A run begins when the rep creates `00_question.md` in a new run directory. The format is intentionally lightweight:

```markdown
# Question

The member's verbatim question, as typed by the rep.

> Context: optional blockquote — anything the rep already knows
> (member's name, plan tier, claim ID, denial code if visible on EOB, etc.).
> Omit this block entirely if there's no extra context.
```

No frontmatter. No required fields beyond the `# Question` heading and the question text. The `01_intake` stage is responsible for structuring whatever the rep wrote; the rep is not responsible for being structured.

---

## Auto-flow (optional, any agentic harness)

For convenience, the repo root contains an `AGENTS.md` that Claude Code, Codex, Cursor, Continue, Aider, and other agentic CLIs/IDEs auto-load. (`CLAUDE.md` is a thin pointer to `AGENTS.md` so Claude Code's preferred filename is also covered — single source of truth.) It chains stages 01–05 into a single prompt: the rep opens the folder, types the member's question, and the agent allocates a new run-id, writes `00_question.md`, walks all 5 stages, writes a per-stage audit log to `runs/<run_id>/_audit.md`, and replies with the final `05_compose-answer.md` content.

This is an ergonomics layer; the per-stage `<stage>/contract.md` `Invocation` blocks remain canonical and are required for running the workspace under any harness that doesn't auto-load `AGENTS.md`. See `AGENTS.md` for the runbook itself, and the README's "Running the pipeline" section for the user-facing description of all three paths (Quick, Manual, Verification).

---

## Voice / persona split — why two files

`shared/rep_persona.md` and `shared/voice_guide.md` are intentionally separate. The persona file describes who the rep is and what they need; the voice guide constrains how the talk-track is phrased. They are split because ICM's "agents load only stage-relevant context" principle is load-bearing here: stages `02_classify`, `03_route`, and `05_compose` all need persona context, but only `05_compose` needs voice constraints. Splitting them keeps each stage's reading list minimal.

Reviewers may reasonably wonder why two files exist for what feels like one concept. The honest answer: it costs a marginal click but earns clean stage isolation. Take it as an intentional design choice, not redundancy.

---

## Where to read first (reviewer on-ramp)

If you have 5 minutes, read these three files in order — they cover the system end-to-end:

1. **`runs/20260510-001-mri-covered/05_compose-answer.md`** — the simplest run's final answer. Shows what the pipeline produces.
2. **`02_classify/contract.md`** — a representative stage contract. Shows how each stage is structured.
3. **`reference/acme_kb/_index.md`** — the KB catalog. Shows the section ID scheme and KB shape across the three categories.

For longer reads, continue with `README.md` (full walkthrough) and any other run under `runs/`.

---

## Provenance

All cited reference material is US-government public domain or public payer template, used for structural inspiration only. No verbatim copying from proprietary payer documents. Specific sources:

- CMS Summary of Benefits and Coverage (SBC) template — structural source for `reference/acme_kb/benefits/benefit_grid.md`.
- Washington Publishing Company CARC/RARC code list (public) — structural and subset source for `reference/acme_kb/claims/denial_codes.md`.
- CMS Medicare Managed Care Manual Chapter 4 (public) — structural source for PA policy criteria language.
- HealthCare.gov plain-English explainers (public) — voice/tone source.

Acme Health Plan is fictional. Any resemblance to a real plan is coincidental.
