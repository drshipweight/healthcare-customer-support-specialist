---
date: 2026-05-12
topic: auto-flow-runtime-optimization
---

# Auto-flow runtime optimization

## Problem Frame

The `AGENTS.md` auto-flow takes 2-3 minutes end-to-end for a single member question — longer than expected for an interactive tool used by a CS rep on a live call with a member. The workspace's identity is an **ICM methodology demonstration**, so the 5-stage artifact set (`01_intake.md` → `05_compose-answer.md`), the canonical per-stage schemas, the audit trail (`_audit.md`), and per-stage cognitive isolation are all load-bearing for reviewers and must be preserved. Optimization is bounded to the orchestrator layer (`AGENTS.md`) and to the surface of stage contracts (output schemas, prompt prose) — not to the pipeline shape itself.

The target is **under 90 seconds** per run, measured on a representative normal-branch question (e.g., a CO-50 denial). The 5 stage output files and the audit trail must remain as they are today.

---

## Actors

- A1. CS representative (human): types the member's verbatim question, reads the final `05_compose-answer.md`, adapts the suggested talk-track before speaking to the member. Latency-sensitive — every second on a live call matters.
- A2. Agentic harness (Claude Code / Codex / Cursor / Continue / Aider): orchestrates the auto-flow per `AGENTS.md`. The orchestrator and the per-stage executor are the same agent inside the same session.
- A3. Methodology reviewer (human): reads run artifacts and contracts after the fact. Cares about ICM faithfulness — the audit trail, the per-stage artifact separation, and the declared inputs per stage.

---

## Key Flows

- F1. **Normal-branch auto-flow (the hot path).**
  - **Trigger:** Rep types a Bucket-A member question.
  - **Actors:** A1, A2.
  - **Steps:** Allocate run-id → write `00_question.md` → initialize `_audit.md` → execute stages 01-05 sequentially → reply with the final answer.
  - **Outcome:** Rep sees `05_compose-answer.md` contents in chat; all 5 stage files + `_audit.md` exist on disk.
  - **Covered by:** R1, R2, R3, R5, R7, R8, R9.

- F2. **Short-circuit branches (intake error, out-of-scope, no-KB-match).**
  - **Trigger:** Same as F1.
  - **Actors:** A1, A2.
  - **Steps:** Same allocation; stages 01 and/or 02 produce a short-circuit signal; stages 03/04 produce their declared empty-stub outputs; stage 05 produces the appropriate branch.
  - **Outcome:** All 5 stage files still exist on disk (including empty stubs where applicable); rep sees the appropriate branch's talk-track. **The artifact set is identical to F1 in shape.**
  - **Covered by:** R4, R7, R8.

- F3. **Methodology review (read-only).**
  - **Trigger:** A3 opens a committed run after the fact.
  - **Actors:** A3.
  - **Steps:** Reads `_audit.md` to see which files each stage drew on → opens stage files in order → cross-references against `<stage>/contract.md` Outputs schemas.
  - **Outcome:** Reviewer can verify ICM faithfulness without re-running the pipeline.
  - **Covered by:** R6, R10.

---

## Requirements

**Orchestrator (AGENTS.md auto-flow)**

- R1. The auto-flow runbook performs a single parallel pre-load of all stage contracts (`0[1-5]_*/contract.md`), all `shared/*.md` files, and `reference/acme_kb/_index.md` at run start, between Step 1 (allocate run-id) and Step 4 (run stages).
- R2. The "re-read the stage's `contract.md` for this run" rule (`AGENTS.md` Step 4.1) is relaxed: each stage may rely on contracts loaded at run start, and only re-reads if the contract is not in active context.
- R3. Stage execution remains sequential, one reasoning round per stage. Per-stage cognitive isolation is preserved — during stage N's reasoning, the agent must scope its attention to that stage's declared inputs even though other files are in context.
- R4. On a short-circuit signal (intake `error: empty_input`, classify `out_of_scope`, route `no_kb_match`), the orchestrator writes the deterministic empty-stub outputs for stages 03 and 04 (per their contracts' empty-extract sections) in a single parallel `Write` batch with `05_compose-answer.md` — not as separate per-stage reasoning rounds.
- R5. `04_extract` issues a single parallel `Read` batch for all KB files needed to resolve its pointers (including cross-references), not sequential reads.
- R6. `_audit.md` is written **once** at the end of the run (or on first failure), accumulating all per-stage entries in working memory rather than appending after each stage. Audit content is unchanged.

**Stage contract surface (schemas + prose)**

- R7. The `02_classify.md` rationale field schema changes from "2-4 sentences explaining the classification" to **"1 sentence (≤30 words) naming the decisive signal"**. Existing runs are not retroactively updated.
- R8. The per-stage `Invocation` blocks at the bottom of each `<stage>/contract.md` are removed from the contracts and consolidated into a new section of `README.md` under "Running the pipeline → Manual path". The contracts retain stage purpose, inputs, process, outputs, and failure modes.
- R9. The templates in `04_extract/contract.md` and `05_compose/contract.md` are clarified to explicitly require the model emit only the chosen branch's headers (extracted-passages OR empty-extract for `04`; normal OR out-of-scope OR needs-clarification for `05`) — not all branches.

**Verification**

- R10. A one-time baseline measurement is performed before any of the above changes ship: per-stage timestamps appended to `_audit.md` on 2-3 representative questions, to confirm the optimization plan targets the actual bottleneck (generation vs. first-token/tool overhead). Timestamps are removed from `_audit.md` after the baseline is captured — they are not a permanent feature.

---

## Acceptance Examples

- AE1. **Covers R1, R2, R3.** Given a fresh Claude Code session and a Bucket-A question like *"Is MRI covered?"*, when the auto-flow runs, the orchestrator issues one parallel `Read` covering 10 files (5 contracts + 4 shared + `_index.md`) before any stage executes, and no stage thereafter re-reads its own `contract.md`. The 5 stage output files are produced in order, each matching its contract's `Outputs` schema.
- AE2. **Covers R4, F2.** Given a Bucket-A question that classify decides is `out_of_scope` (e.g., *"How do I update my address on file?"*), when the auto-flow runs, stages 03 and 04 do **not** execute as separate reasoning rounds. Their empty-stub output files exist on disk after the run, with `pointers: []` / `empty_reason: out_of_scope` / `empty extract` populated deterministically from the upstream state.
- AE3. **Covers R6.** Given any successful auto-flow run, when the run completes, `_audit.md` exists with five `## <stage_name>` entries and the `Files read` / `Output` fields populated per `AGENTS.md` Step 4.5 — identical content to today, but written via a single `Write` call rather than five appends.
- AE4. **Covers R7.** Given a normal-branch run, when `02_classify.md` is inspected, the `## Rationale` section contains exactly one sentence (≤30 words) that names the decisive signal (e.g., "Denial code `CO-50` is present, so `claims` is the only applicable label.") rather than 2-4 sentences of prose.
- AE5. **Covers R10.** Given the baseline-measurement step, when 3 representative runs complete with timestamps appended, the resulting per-stage seconds clearly identify which stages dominate the total runtime, and the breakdown is captured in the planning document before any code changes ship.

---

## Success Criteria

- **Human outcome (A1):** A representative normal-branch question completes in **under 90 seconds** wall-clock time from rep typing to `05_compose-answer.md` reply, measured on a cold Claude Code session.
- **Methodology preservation (A3):** A reviewer opening a post-optimization run sees an identical artifact set — same 5 files, same audit trail — as today, with the only schema-level diff being the tighter `02_classify.md` rationale (R7) and the clarified branch templates (R9).
- **Downstream handoff:** `ce-plan` receives this requirements doc, the baseline measurement output (per R10), and the current `AGENTS.md` / contract files as inputs. Planning should not need to reinvent which levers to pull or what the artifact contract is.

---

## Scope Boundaries

- **Out of scope:** Merging or eliminating stages (the "Approach C" single-pass auto-flow). Per-stage cognitive isolation is preserved.
- **Out of scope:** Model-tiering across stages (spawning Haiku sub-agents for `01_intake` / `02_classify` / `03_route`). Worth revisiting later if A+B underdelivers, but excluded from this round — orchestration overhead is unmeasured and may cancel savings.
- **Out of scope:** Question-fingerprint cache (a "stage 0" that returns prior answers for near-identical questions). Adds methodology surface area not justified at the current target.
- **Out of scope:** Restructuring `reference/acme_kb/` (e.g., one file per section ID for faster extracts). Touches the KB shape; not needed to hit 90s.
- **Out of scope:** Changes to manual-path execution (paste-the-`Invocation`-block-at-a-time). The Invocation blocks themselves move (R8), but the manual workflow remains per-stage.
- **Out of scope:** Compressing `Failure modes` prose in contracts. Runtime-relevant; the line savings aren't worth the risk to error handling consistency.

---

## Key Decisions

- **ICM-first framing.** The 5-stage artifact set and per-stage cognitive isolation are non-negotiable. This explicitly rules out Approach C (single-pass auto-flow) for this round, even though it would deliver the biggest single speedup.
- **Preserve the empty-stub artifacts.** In the short-circuit case (R4), the orchestrator writes the 03/04 empty-stub files deterministically rather than skipping them, because the "every stage produces a file" invariant is part of what reviewers verify.
- **Move Invocation blocks to README, not to per-stage `invocation.md`.** Avoids file proliferation; matches where humans already look for "how do I run this."
- **Compress rationale fields (R7), not failure modes.** Rationales are reviewer-comprehension nice-to-haves; failure modes are runtime-relevant.
- **Measure before optimizing (R10).** A one-time baseline removes guesswork about whether prompt caching, generation tokens, or tool overhead is dominant.

---

## Dependencies / Assumptions

- **Prompt caching is available and effective in Claude Code** with the pre-load pattern in R1. If prompt caching is not actually kicking in (e.g., due to harness-level details), the speedup from R1+R2 will be smaller than expected and the baseline measurement (R10) needs to confirm this before shipping.
- **Parallel tool calls work in Claude Code today.** The harness supports issuing multiple `Read` / `Write` calls in a single message and executing them concurrently. This is currently true and is the substrate for R1, R4, and R5.
- **Existing committed runs are append-only / frozen.** R7's rationale-schema change is forward-only; old runs in `runs/` keep their longer rationales as-is.
- **No changes to per-stage Inputs lists.** Each stage's declared input set in its `contract.md` is unchanged. Only the orchestration around reads, and the prose volume of selected output fields, changes.

---

## Outstanding Questions

### Resolve Before Planning

*(none)*

### Deferred to Planning

- [Affects R10][Technical] What timestamp format goes into `_audit.md` for the one-time baseline — wall-clock per-stage, or also TTFT vs. generation if measurable? Planning decides based on what's actually measurable inside Claude Code's tool surface.
- [Affects R8][Technical] When moving Invocation blocks to `README.md`, does the README need a new section header or do they slot into the existing "Running the pipeline → Manual path" subsection? Planning resolves based on the current README structure.
- [Affects R6][Technical] How does `_audit.md` get written on a mid-pipeline failure (where the run terminates after stage 02 with an upstream error)? Options: write partial audit before failure-out, vs. always write only at terminal step. Planning decides — both are valid; tradeoff is partial-info-on-failure vs. one-write simplicity.
- [Affects R1][Needs research] Does the pre-load benefit from explicitly including `AGENTS.md` itself in the parallel batch, or is `AGENTS.md` already in context by virtue of being the runbook? Planning verifies.

---

## Next Steps

-> `/ce-plan` for structured implementation planning
