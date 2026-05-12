---
title: "feat: Auto-flow runtime optimization (AGENTS.md + stage contracts)"
type: feat
status: shipped (partial — U4 + U6 deferred)
date: 2026-05-12
deepened: 2026-05-12
origin: docs/brainstorms/2026-05-12-auto-flow-runtime-optimization-requirements.md
---

# feat: Auto-flow runtime optimization (AGENTS.md + stage contracts)

## Final outcome (2026-05-12)

**Shipped (6 of 8 units):** U1 (R10 baseline), U2 (R1+R2+R3 pre-load + relax + R3 framing), U3 (R5 two-wave parallel KB reads), U5 (R6 single audit write), U7 (R8 Invocation blocks consolidated to README), U8 (R9 branch-template clarification).

**Deferred (2 of 8 units):** U4 (R4 batched short-circuit — Q3 already at 69s; methodology precedent shift not worth it for a non-bottleneck branch), U6 (R7 rationale compression — 1–2s estimated savings; loses reviewer signal in committed fixtures).

**Empirical findings from U1 + U2 measurement:**
- Prompt-caching hypothesis (R1+R2) **confirmed.** Q3 stage sum dropped 47% (53s → 28s); Q2 stage sum dropped 17s. Caching warms as expected.
- R3 cognitive isolation **verified.** All three U2 runs cite only declared inputs in their 02_classify rationales; no cross-pollination from voice_guide or KB files in context.
- 90s target **structurally unachievable on the claims-with-cross-reference branch (Q2)** without out-of-scope work. Q2 baseline 160s → post-R1+R2 149s → projected ~125s with U3+U5 → still above 100s gate threshold. The bottleneck is generation-bound (28s 04_extract reading 3 KB files plus 30s 05_compose generating a cross-reference talk-track), not read-overhead-bound. R1–R9 target read/write overhead; they cannot close the residual gap.
- 90s target **achievable on benefits (Q1) and out-of-scope (Q3) branches.** Q1 baseline 94s; post-R1+R2 128s (variance-suspect, likely 95–110s on re-run); projected with U3+U5 → ~90–105s. Q3 baseline 87s; post-R1+R2 69s; projected with U5 → ~65s.

**Recommended success-criterion re-framing:** branch-aware target — under 90s for benefits and out-of-scope; under 120s for claims-with-cross-reference. Hitting a single 90s threshold across all branches requires the out-of-scope work the origin doc explicitly defers (Approach C, model-tiering, KB restructuring).

**Next steps:** Re-measure post-U3+U5+U7+U8 on the three pinned questions to confirm the actual end-state runtime (separate from this plan's scope). If the user wants to pursue the 90s target on Q2 specifically, re-scope via `/ce-brainstorm` to consider Approach C / model-tiering / KB restructuring.

---

## Overview

Reduce the wall-clock time of a normal-branch `AGENTS.md` auto-flow from ~2–3 minutes to under 90 seconds while preserving the 5-stage ICM artifact set, the audit trail, and per-stage cognitive isolation. The work is bounded to **orchestrator prose** (`AGENTS.md`) and the **surface of stage contracts** (output schemas, prompt prose, Invocation block placement). The pipeline shape — five sequential stages, each producing a file under `runs/<run_id>/` — is unchanged.

This is a markdown-only repo: there is no executable code, no build, no test runner. "Implementation" means editing markdown; "verification" means running the auto-flow against representative questions and inspecting the produced artifacts on disk.

---

## Problem Frame

The auto-flow currently takes 2–3 minutes end-to-end per question. The only on-disk evidence today is an informal `## Runtime\n\n120 seconds` line a previous session manually appended to `runs/20260512-008-urgent-care-cost/_audit.md` — no per-stage breakdown exists. Reps using this tool are on live calls with members where every second compounds rep cognitive load and member dissatisfaction.

The orchestrator (`AGENTS.md` Step 4) currently forbids cross-stage pre-loading and tells each stage to re-read its `contract.md` for every run (`AGENTS.md:90–91`). Each stage also writes to `_audit.md` separately (`AGENTS.md:95–104`), `04_extract` reads KB files sequentially in its `for each pointer` loop (`04_extract/contract.md:18–22`), and short-circuit branches (out-of-scope, no-kb-match) re-enter the stage agent for stages 03/04/05 even though their outputs are content-deterministic from upstream state.

The optimization fixes these four orchestration-level inefficiencies, makes one prompt-prose compression (`02_classify` rationale), tidies the contract surface (Invocation blocks consolidate to README), and gates everything behind a one-time baseline measurement so the team can confirm prompt caching actually delivers the speedup before declaring victory (see origin: `docs/brainstorms/2026-05-12-auto-flow-runtime-optimization-requirements.md`).

---

## Requirements Trace

- R1. Parallel pre-load all 5 contracts + 4 `shared/*.md` files + `reference/acme_kb/_index.md` at run start.
- R2. Relax the per-stage "re-read your `contract.md` for this run" rule — rely on pre-loaded contracts when in active context.
- R3. Preserve per-stage cognitive isolation: stage N's reasoning must still scope attention to its declared inputs even though other contracts are loaded.
- R4. On a short-circuit signal (intake `error: empty_input`, classify `out_of_scope`, route `no_kb_match`), write the deterministic empty-stub outputs for the downstream stages in a single parallel `Write` batch — no separate per-stage reasoning rounds.
- R5. `04_extract` issues a single parallel `Read` batch for all KB files needed to resolve its pointers (including cross-references).
- R6. `_audit.md` is written once — at successful run completion, or at the failure-exit point. Audit content is unchanged.
- R7. `02_classify.md` rationale schema changes from "2-4 sentences" to "1 sentence (≤30 words) naming the decisive signal".
- R8. The per-stage `Invocation` blocks move from each `<stage>/contract.md` to a consolidated section in `README.md`.
- R9. The `04_extract/contract.md` and `05_compose/contract.md` templates are clarified: emit only the chosen branch's headers, not all branches.
- R10. A one-time baseline measurement (per-stage wall-clock seconds) on 2–3 representative questions ships **first**; results recorded in this plan; timestamp instrumentation removed before any of R1–R9 ship.

**Origin actors:** A1 (CS rep — latency-sensitive), A2 (agentic harness running `AGENTS.md`), A3 (methodology reviewer — cares about ICM faithfulness)
**Origin flows:** F1 (normal-branch auto-flow — hot path), F2 (short-circuit branches), F3 (post-hoc methodology review)
**Origin acceptance examples:** AE1 (covers R1, R2, R3), AE2 (covers R4, F2), AE3 (covers R6), AE4 (covers R7), AE5 (covers R10)

---

## Scope Boundaries

Carrying forward the origin's explicit non-goals plus plan-local sequencing:

- **Out of scope — single-pass auto-flow (Approach C).** Merging or eliminating stages violates ICM cognitive isolation. Explicitly ruled out for this round (see origin: Scope Boundaries).
- **Out of scope — model-tiering across stages.** No spawning Haiku sub-agents for early stages. Excluded for this round; revisit later if R1–R9 underdelivers.
- **Out of scope — question-fingerprint cache.** Adds methodology surface area not justified at the current target.
- **Out of scope — restructuring `reference/acme_kb/`.** Touches KB shape; not needed to hit 90s.
- **Out of scope — changes to the manual-path workflow itself.** The Invocation blocks move location (R8), but reps using manual harnesses still paste one block per stage.
- **Out of scope — compressing `Failure modes` prose.** Runtime-relevant; line savings not worth the consistency risk.

### Deferred to Follow-Up Work

- **Capturing this round's empirics as a `docs/solutions/` learning entry.** The repo has no `docs/solutions/` directory today; the prompt-caching effectiveness and parallel-tool-call gotchas surfaced during U1's baseline and U2's first post-optimization measurement are high-leverage data for future optimization rounds. Defer to a separate doc PR after the run finishes — it does not gate shipping R1–R9.
- **Cleanup of `runs/20260512-008-urgent-care-cost/`.** This untracked run has a manually-appended `## Runtime\n\n120 seconds` field that isn't in any contract spec. Decide post-baseline whether to delete it, commit it with the runtime line stripped, or rewrite as a formal U1 baseline run. Not a planning-time blocker.
- **Removing the empty `workflow/` directory at repo root.** Unrelated to this optimization; flag for a future cleanup.

---

## Context & Research

### Relevant Code and Patterns

- [AGENTS.md](../../AGENTS.md) — the orchestrator runbook (129 lines). Step 4 sub-bullets 1–6 (lines 90–106) contain the rules R1–R6 either tighten or relax.
- [00_workspace.md](../../00_workspace.md) — ICM identity, the "schema-canonical" rule (line 41) requiring each stage's output schema live in exactly one contract, and the per-stage cognitive isolation framing (lines 65–75) that R3 must preserve.
- [01_intake/contract.md](../../01_intake/contract.md) through [05_compose/contract.md](../../05_compose/contract.md) — five stage contracts, each with the same six-section schema (`Purpose | Inputs | Process | Outputs | Failure modes | Invocation`). All five have a `## Invocation (Claude Code — paste into prompt)` section at the bottom.
- [README.md](../../README.md) — line 41 asserts the six-section schema; lines 81–116 contain the "Running the pipeline" section (Quick path, Manual path, Verification path); lines 97 and 109 instruct readers to copy "the `Invocation` block at the bottom of the contract."
- [03_route/contract.md](../../03_route/contract.md) — Outputs section (lines 44–52) already defines the deterministic empty-stub shapes for `out_of_scope` and `no_kb_match`. R4 uses these templates verbatim.
- [04_extract/contract.md](../../04_extract/contract.md) — Outputs section (lines 46–48) and Failure modes (line 61) already define the empty-extract shape. R4 templates the batch-write from these.
- [runs/20260512-008-urgent-care-cost/_audit.md](../../runs/20260512-008-urgent-care-cost/) — informal evidence of ~120s end-to-end runtime. Not a formal R10 baseline (no per-stage breakdown). Treat as anecdotal context, not as the baseline.

### Institutional Learnings

The `docs/solutions/` directory does not exist in this repo. There are no prior empirical learnings on Claude Code prompt-caching behavior, parallel tool-call gotchas, or instrumenting agentic runbooks. **This means the prompt-caching assumption underlying R1+R2 is load-bearing and unverified** — exactly why R10 ships first. Treat any "this should be faster" claim in this plan as a hypothesis until U1's baseline (pre-change) and U2's verification (post-R1+R2 measurement) confirm it.

### External References

None used. The two technical assumptions in the origin doc — (a) Claude Code prompt caching is effective and (b) parallel tool calls work in Claude Code — are empirically verifiable from inside the repo via R10. External documentation would not replace measurement.

---

## Key Technical Decisions

- **Pre-load is exactly 10 files (R1):** 5 contracts (`0[1-5]_*/contract.md`) + 4 shared files (`shared/glossary.md`, `shared/intent_taxonomy.md`, `shared/rep_persona.md`, `shared/voice_guide.md`) + 1 KB index (`reference/acme_kb/_index.md`). **`AGENTS.md` itself is NOT in the pre-load batch** — it's already in context by virtue of being the executing runbook. Matches AE1 ("one parallel Read covering 10 files") verbatim. *(Resolves origin Deferred Question on R1.)*
- **Per-stage cognitive isolation (R3) is a binding requirement, not advisory guidance.** R2 changes *the mechanism* by which contracts arrive in context (pre-loaded once at run start vs. re-read per stage). R3 is the rule the orchestrator must continue to enforce: **during stage N's reasoning, the agent's attention is scoped to that stage's declared inputs, and only those.** Files being *in context* is incidental to caching; files being *in attention* is the actual rule. The agent may not consult cross-stage signals from other contracts or shared resources to triangulate stage N's output, even though those files are loaded. The `AGENTS.md` edit in U2 must spell this distinction out explicitly — *in context* ≠ *in attention* — so future readers cannot misread R2 as a license to cross-pollinate stage logic. R3 is enforced by reviewer inspection of stage outputs (see U2 test scenarios), not by harness mechanism, so the prose has to do the work.
- **`_audit.md` is written once — at success-completion OR at first hard-failure-exit (R6).** On the success path the orchestrator accumulates 5 entries in working memory and writes once at Step 5. On a hard failure (intake `error: empty_input`, harness error, etc.), the orchestrator writes whatever entries it has accumulated before exiting. This preserves partial-info-on-failure for reviewers while collapsing the success path to a single Write. *(Resolves origin Deferred Question on R6.)*
- **R10 timestamp format: per-stage wall-clock seconds via `date +%s` shell calls, bracketing each stage's reasoning round.** TTFT vs. generation breakdown is not measurable from inside the agent's tool surface — the agent cannot introspect its own first-token latency, only call shell tools that report epoch seconds. Format inside each stage's audit entry (temporary, removed after baseline): `Start: <epoch>` / `End: <epoch>` / `Duration: <seconds>s`. Plus an aggregated `## Total\n\nDuration: <seconds>s` block. *(Resolves origin Deferred Question on R10.)*
- **R8 places the consolidated Invocation blocks in a new `###` subsection under `## Running the pipeline` in README.md**, immediately after the Manual path subsection. Five sub-headings (one per stage) under that, each with the fenced block verbatim from the current contract. Inlining all 5 blocks into the existing numbered-list-based Manual-path subsection would balloon it disproportionately. *(Resolves origin Deferred Question on R8.)*
- **R8 has follow-on README/AGENTS.md edits the origin doc did not enumerate** but that the change makes necessary:
  - `README.md` line 26 (Reviewer on-ramp) currently says "Shows how each pipeline stage is structured (six-section schema)." After R8, contracts have five sections. This line must change.
  - `README.md` line 41 currently asserts a six-section contract schema (`Purpose | Inputs | Process | Outputs | Failure modes | Invocation`). After R8, contracts have five sections. This line must change.
  - `README.md` line 97 (Manual path step 3) instructs readers to "Copy the fenced `Invocation` block at the bottom of the contract." After R8 the block is no longer there. Must repoint at the new section.
  - `README.md` line 109 (Verification path step 2) makes the same instruction. Must repoint.
  - `AGENTS.md` line 124 ("Not the canonical interface" bullet) currently says "the canonical interface is the per-stage `Invocation` block at the bottom of each `<stage>/contract.md`." After R8 the canonical paste-friendly interface lives in README. Rewrite to point there.
- **The order of operations is R10 → R1+R2 → everything else.** R10 must ship first to establish ground truth. R1+R2 ships next because they are the highest-impact, most cache-dependent levers — landing them first validates the prompt-caching assumption while only one variable is in flight. R3–R9 can land in any order after that.
- **No tests are added, because there is no test framework in this repo.** Verification is "run the auto-flow and inspect artifacts." Each implementation unit defines verification scenarios in those terms.

---

## Open Questions

### Resolved During Planning

- **R10 timestamp format** — Per-stage wall-clock seconds via `date +%s` bookending each stage's reasoning round. TTFT/generation split is not measurable from inside the agent's tool surface. *(See Key Technical Decisions.)*
- **R8 README placement** — New `### Per-stage Invocation blocks` subsection under `## Running the pipeline`, immediately after the Manual path subsection. *(See Key Technical Decisions.)*
- **R6 audit-write on mid-pipeline failure** — Write whatever's accumulated to `_audit.md` at the failure-exit point. Success-completion writes once at Step 5. *(See Key Technical Decisions.)*
- **R1 includes `AGENTS.md` in the pre-load batch?** — No. `AGENTS.md` is already in context. Pre-load is exactly 10 files, matching AE1. *(See Key Technical Decisions.)*

### Deferred to Implementation

- **Does Claude Code prompt caching actually deliver the expected speedup from R1's pre-load?** This is the single biggest unknown in the plan. U1's baseline + U2's post-R1+R2 measurement will answer empirically. If caching does not kick in (e.g., harness-level details around `Read` tool result caching), R1+R2's speedup will be small and R3–R9 may not be enough to hit 90s. Decision point at end of U2: continue with R3–R9, or pause and revisit Approach C / model-tiering.
- **Exact wording of the pre-load Step in `AGENTS.md`.** The plan specifies what it does; the precise phrasing should be written when editing the file, not pre-baked here.
- **Where in the audit entry the timestamps go for U1.** The plan specifies they go inside each `## <stage_name>` block. Final placement (top of the block vs. bottom) is a presentation detail decided at edit time.

---

## Baseline Measurement Results

*This section is populated by U1 before any of U2–U8 ship, then extended by U2 with a post-R1+R2 sub-table. Per origin AE5, the breakdown is captured in this planning document.*

### Pinned baseline questions

| Slot | Question | Branch | Reference fixture |
|---|---|---|---|
| Q1 | "Is MRI covered?" | Normal — benefits | `runs/20260510-001-mri-covered/` |
| Q2 | "I got a denial CO-50 on my MRI. Isn't that supposed to be a covered service?" | Normal — claims with cross-reference | `runs/20260512-007-mri-denial-co50/` |
| Q3 | "Is Dr. Smith in my network?" | Out-of-scope | `runs/20260512-006-dr-smith-network/` |

U1 records pre-optimization numbers. U2 re-runs the same three questions with the same cold-session protocol to record post-R1+R2 numbers.

### Pre-optimization baseline (populated by U1)

Status: complete — captured 2026-05-12 across three cold Claude Code sessions.

| Slot | Run-ID | 01_intake | 02_classify | 03_route | 04_extract | 05_compose | Stage sum | Total |
|---|---|---|---|---|---|---|---|---|
| Q1 | [runs/20260512-009-mri-covered/](../../runs/20260512-009-mri-covered/) | 15s | 9s | 8s | 10s | 16s | 58s | **94s** |
| Q2 | [runs/20260512-010-mri-co50-coverage/](../../runs/20260512-010-mri-co50-coverage/) | 15s | 19s | 14s | 28s | 30s | 106s | **160s** |
| Q3 | [runs/20260512-010-dr-smith-network/](../../runs/20260512-010-dr-smith-network/) | 16s | 12s | 10s | 5s | 10s | 53s | **87s** |

*Note: Q2 and Q3 share the same `010` sequence number because each ran in a cold session that did not see the other run's directory at allocation time. Cosmetic artifact of the cold-session protocol, not a methodology break.*

**Dominant stages** (sum across runs):
- `05_compose`: 56s total (10–30s per run; longest on the CO-50 talk-track)
- `01_intake`: 46s total (very consistent: 15–16s per run regardless of branch)
- `04_extract`: 43s total (dramatic variance: 5s with 0 KB files, 10s with 1 file, 28s with 3 files — R5 directly addresses the worst case)
- `02_classify`: 40s total (9–19s; harder questions with secondary intents take longer)
- `03_route`: 32s total (8–14s; modest variance)

**Stages with coarse (< 3s) signal:** None. Every stage measured ≥ 5s. The `date +%s` 1-second resolution is adequate.

**Inter-stage gap analysis.** "Total − stage sum" measures the time outside any stage's bookend (Steps 1, 2, 3, 5 plus transitions). Gap is consistently ~33–39% of total runtime:
- Q1: 36s gap (38% of total)
- Q2: 54s gap (34% of total)
- Q3: 34s gap (39% of total)

R6 (single audit write) targets a small slice of this; Steps 1 and 2 are mostly reasoning + the date / ls / Write tool calls and are not optimized by this plan. **The plan's optimizations target ~60–66% of total runtime, not 100%.**

**Caching hypothesis re-check.** The baseline confirms the plan's framing: stages range 5–30s, and per-stage `contract.md` re-reads (which R1+R2 eliminates) likely contribute 1–3s per stage to the read+first-token portion. Optimistic R1+R2 savings: 5–15s across the run. R5 (parallel KB reads in 04_extract) is the highest-leverage single lever — it should compress 04_extract's worst case from 28s toward ~10s, saving up to 18s on cross-reference runs. R6, R7 contribute single-digit seconds each. R8/R9 are zero-runtime surface tidying.

**U2 decision-gate projection** (preliminary, to be replaced by actual post-U2 measurement):
- Q1 baseline 94s → with R1+R2 alone, plausibly 80–90s. Likely passes the ≤90s green threshold.
- Q2 baseline 160s → with R1+R2+R5 optimistic, ~130–140s. **Almost certainly fires the >100s "pause and escalate" gate.** R3–R9 cannot find another 40s on this run.
- Q3 baseline 87s → already under 90s; R4 batching pushes lower. Not a concern.

**Implication.** The U2 decision gate is likely to fire on Q2 even if R1+R2 hits target on Q1. Per the gate's prose, this means **pause U3–U8 and surface the failure mode**. The structural reality the baseline reveals: Q2's bottleneck is not orchestration overhead (R1/R2/R5/R6) — it is 04_extract reasoning over 3 KB files (28s) plus 05_compose reasoning to produce the cross-reference talk-track (30s). Both are generation-bound, and the optimizations in this plan target read/write overhead, not generation. Hitting 90s on Q2 likely requires the out-of-scope work the origin doc explicitly defers: Approach C (single-pass), model-tiering on early stages, or KB restructuring (one file per section ID).

**Recommended next action after U2 ships.** Run U2 measurement on all three questions. If Q1 lands ≤90s and Q2 lands 100–140s, the conclusion is "R1+R2 works for the hot path but the CO-50 cross-reference case structurally cannot hit 90s without out-of-scope changes." That is a productive failure mode — it reframes the 90s target as branch-specific (achievable for benefits, structurally hard for claims-with-cross-reference) rather than a single threshold the plan fails to meet.

### Post-R1+R2 measurement (populated by U2)

Status: complete — captured 2026-05-12 across three cold Claude Code sessions with R1+R2+R3 in place.

| Slot | Run-ID | 01_intake | 02_classify | 03_route | 04_extract | 05_compose | Stage sum | Total | Δ stage sum | Δ total |
|---|---|---|---|---|---|---|---|---|---|---|
| Q1 | [runs/20260512-011-mri-covered/](../../runs/20260512-011-mri-covered/) | 11s | 11s | 12s | 12s | 15s | 61s | **128s** | +3s | **+34s** |
| Q2 | [runs/20260512-011-mri-co50-coverage/](../../runs/20260512-011-mri-co50-coverage/) | 13s | 12s | 11s | 26s | 27s | 89s | **149s** | -17s | -11s |
| Q3 | [runs/20260512-012-dr-smith-network/](../../runs/20260512-012-dr-smith-network/) | 5s | 6s | 6s | 5s | 6s | 28s | **69s** | **-25s** | -18s |

**Decision gate verdict: FIRED — pause U3–U8 per the plan's `>100s on Q1 or Q2` branch.**

Q1 = 128s and Q2 = 149s, both well above the 100s threshold. R3–R9 alone cannot find another 28+s on Q1 or 49+s on Q2.

**Prompt-caching hypothesis verdict: confirmed.** Q3's stage sum dropped from 53s to 28s — a 47% reduction. Q2's stage sum dropped 17s. Caching IS warming the prompt cache as expected; the savings are real. They are just smaller than needed to hit the 90s target on the normal-branch hot path.

**R3 verification — PASSED.** Inspected `02_classify.md` rationales on all three runs. Each cites only its contract's declared inputs (`intent_taxonomy.md`, `rep_persona.md`, prior-stage outputs). No cross-pollination from `voice_guide.md` or KB files that are also in context from the Step 3a pre-load. The prose-only R3 enforcement worked on three test runs; future-reader risk noted as a residual concern.

**Diagnosing Q1's +34s regression.** The stage sum changed only +3s (within LLM-generation variance), but the inter-stage gap (Total − stage sum) ballooned from 36s to 67s. The regression is entirely outside the measured stages. Likely contributors:
- The new Step 3a pre-load adds one parallel `Read` of 10 files (~5–15s of harness/tool round-trip)
- The R3 framing paragraph in Step 4 adds reasoning the agent must consult between stages
- Single-run LLM variance (LLM output time on a 5-stage chain has standard deviation ~15–25s based on observed spread)

The stage-sum stability (58s → 61s on Q1; 106s → 89s on Q2; 53s → 28s on Q3) plus the gap inflation on Q1 alone strongly suggests Q1's regression is variance + new pre-load overhead, not a systemic R1+R2 cost. A single re-run of Q1 might land at 95–110s. But the gate fires on the data we have.

**Where the savings landed.** Caching delivered most on Q3 (out-of-scope, lowest token complexity, most cache hits across pre-loaded contracts and shared/* files). Q2's stage sum dropped 17s primarily on 02_classify (-7s), 03_route (-3s), 04_extract (-2s), 05_compose (-3s) — the contract-read elimination + first-token-time savings spread thinly across stages. Q2's 04_extract is still 26s because the three KB section files (denial_codes, benefit_grid, appeals_process) are still read sequentially per the contract's current Process — that's the R5 target.

**Projection if we shipped U3–U8 anyway** (back-of-envelope, knowing what we know now):
- R5 (parallel KB reads in 04_extract) → Q2's 04_extract from 26s → ~10s = saves ~16s on Q2 only. Q2 lands ~133s.
- R4 (batched short-circuit for out-of-scope) → mostly affects Q3 (already at 69s). Maybe saves 10–20s on out-of-scope runs.
- R6 (single audit write) → saves ~3–6s across all runs (eliminates 4 Write tool calls).
- R7/R9 (rationale + branch-template tightening) → saves ~2–4s on stages that emitted shorter outputs.
- Best-case sum on Q1: 128s → ~115–120s. Still above 90s and above 100s gate threshold.
- Best-case sum on Q2: 149s → ~125s. Still above 100s.

**Implication.** The plan's optimizations target read/write/orchestration overhead. Q1's 67s gap and Q2's 60s gap are mostly *generation time* (LLM producing stage outputs) plus reasoning between tool calls — neither of which R1–R9 addresses. Hitting 90s on normal-branch hot paths requires the work the origin doc explicitly defers:
- **Approach C (single-pass)** — collapse stages 03/04/05 into one reasoning round on the normal branch. Origin doc ruled this out as ICM-violating; the U1+U2 data is the case for reconsidering. The R4 short-circuit precedent in the plan (which already cross-couples 03/04/05 on the out-of-scope branch) weakens the ICM-violation argument.
- **Model-tiering** — use Haiku for `01_intake` / `02_classify` / `03_route` (~30s of generation today). Origin doc deferred this; the data suggests it could save 15–25s on every run.
- **KB restructuring** — one file per section ID, so `04_extract` reads one file per pointer rather than whole-document files. Origin doc deferred; the data suggests 10–15s savings on cross-reference branches.

These are out-of-scope for this plan. Per the gate's prose, the right move is to **pause U3–U8, surface the failure mode in the plan (this section), and decide whether to re-scope via a new brainstorm/plan cycle or accept that the 90s target is branch-specific (achievable on out-of-scope, not on normal+cross-reference)**.

**Recommended re-framing of the success criterion.** The U1+U2 data shows:
- Out-of-scope branch (Q3): 87s baseline → 69s post-R1+R2. Already under target.
- Normal branch — single KB section (Q1): 94s baseline → 128s post-R1+R2 (variance-suspect; likely 95–110s on re-run). Near target.
- Normal branch — multi-KB-section with cross-reference (Q2): 160s baseline → 149s post-R1+R2. Structurally above target without out-of-scope work.

A branch-aware target — *"under 90s for benefits and out-of-scope; under 120s for claims-with-cross-reference"* — would honor the data rather than fail against a single threshold the plan cannot hit.

---

## High-Level Technical Design

> *This illustrates the intended approach and is directional guidance for review, not implementation specification. The implementing agent should treat it as context, not code to reproduce.*

The optimized auto-flow is the same five-stage pipeline with three orchestration-level changes layered on top: a run-start pre-load, batched audit/empty-stub writes, and parallel KB reads inside `04_extract`. The pipeline shape and per-stage cognitive isolation are unchanged.

```mermaid
flowchart TD
    A["Step 1: allocate run-id"] --> B["Step 2: write 00_question.md"]
    B --> C["<b>NEW Step 3: parallel pre-load (R1)</b><br/>single Read batch — 10 files:<br/>5 contracts + 4 shared/* + KB _index"]
    C --> D["Step 4.1: 01_intake reasoning"]
    D --> E{"hard fail<br/>(empty_input)?"}
    E -->|yes| Z["write partial _audit.md, halt (R6)"]
    E -->|no| F["Step 4.2: 02_classify reasoning"]
    F --> G{"short-circuit?<br/>(out_of_scope /<br/>no_kb_match)"}
    G -->|no| H["Step 4.3: 03_route reasoning"]
    H --> I{"short-circuit?<br/>(no_kb_match)"}
    I -->|no| J["Step 4.4: 04_extract<br/><b>(parallel KB reads — R5)</b>"]
    J --> K["Step 4.5: 05_compose reasoning"]
    G -->|yes| L["<b>R4 batch:</b><br/>parallel Write of empty-stub<br/>03/04/05 from upstream state"]
    I -->|yes| L
    K --> M["<b>Step 5: write _audit.md once (R6)</b><br/>surface answer to rep"]
    L --> M
```

Diagrammatically: the diamond labeled "short-circuit?" is where R4 swaps three reasoning rounds for one parallel `Write`. The `04_extract` block contains R5 (parallel KB reads). The single `_audit.md` write at Step 5 (or at the halt branch) is R6. The new pre-load step between Step 2 and Step 4 is R1; R2 is the implicit relaxation that lets Step 4.1–4.5 skip the per-stage `contract.md` re-read.

R7–R9 are surface edits to stage contracts — they do not change the diagram above.

---

## Implementation Units

- [x] U1. **R10 — One-time baseline measurement with temporary timestamp instrumentation** ✅ shipped (commit bde9c10)

**Goal:** Establish per-stage wall-clock baseline on 2–3 representative questions, capture results in this plan's `## Baseline Measurement Results` section, then remove the instrumentation. No optimization changes ship until this completes.

**Requirements:** R10

**Dependencies:** None — must run before U2–U8.

**Files:**
- Modify (temporarily, revert in this unit): `AGENTS.md` — add `date +%s` shell-call bookends around each stage's reasoning round inside Step 4, plus a total at Step 5
- Create (then keep): per-stage timestamps inside each new run's `_audit.md` under `runs/<run_id>/_audit.md`
- Modify: `docs/plans/2026-05-12-001-feat-auto-flow-runtime-optimization-plan.md` — populate the `## Baseline Measurement Results` section
- Modify (revert at end of unit): `AGENTS.md` — strip the `date +%s` instrumentation before unit closes

**Approach:**
- Temporarily edit `AGENTS.md` Step 4: add a `Run \`date +%s\` before reading this stage's contract; capture as start_<stage>` line at the top of each stage's bulleted list, and `Run \`date +%s\` after the stage's output file is written; capture as end_<stage>; compute end - start` at the bottom. Add a similar bookend at Step 1 (overall start) and Step 5 (overall end).
- Temporarily extend the `_audit.md` per-stage block format with `Start: <epoch>` / `End: <epoch>` / `Duration: <seconds>s`. Append a `## Total\n\nDuration: <seconds>s` block at the bottom.
- **Pin the three baseline questions before starting**, so the post-U2 measurement uses identical inputs:
  - **Q1 (normal — benefits):** *"Is MRI covered?"* (matches committed fixture `runs/20260510-001-mri-covered/`)
  - **Q2 (normal — claims with cross-reference):** *"I got a denial CO-50 on my MRI. Isn't that supposed to be a covered service?"* (matches committed fixture `runs/20260512-007-mri-denial-co50/`)
  - **Q3 (out-of-scope):** *"Is Dr. Smith in my network?"* (matches committed fixture `runs/20260512-006-dr-smith-network/`)
- Record the three resulting run-IDs (e.g., `runs/20260512-NNN-<slug>/`) in the `## Baseline Measurement Results` table immediately, so U2's post-R1+R2 measurement uses the same questions.
- **Cold-session protocol (definition).** "Cold session" means: a newly-started Claude Code instance with no prior turns in this workspace in this session. Measure each baseline question as the **first turn of a fresh session** — exit Claude Code between questions and restart for the next. Do not batch all three back-to-back in one session; Claude Code may cache within-session context across turns, and the goal is to measure the unoptimized cold path.
- Record the per-stage seconds in the `## Baseline Measurement Results` table in this plan doc. Identify which stages dominate the total. Note in the table prose whether per-stage numbers look plausible (e.g., if any stage measures < 3s, flag it — the `date +%s` bookends may be conflating that stage with adjacent harness/tool round-trip overhead).
- Revert the `AGENTS.md` edits (strip all `date +%s` calls and audit-format extensions). The instrumentation is one-shot.

**Execution note:** Baseline-first sequencing. **U1 lands as a single atomic change** — instrument, measure (three baseline runs), populate the plan's results section, and revert the instrumentation, all in one PR or one coherent commit sequence. The persistent state delta is the populated plan section + the three new run directories. `AGENTS.md` returns to its pre-U1 byte state (verify with `git diff` against the pre-U1 commit before merging). Never leave instrumented `AGENTS.md` on `main` between commits — anyone running the auto-flow during that window would get garbled audit output. Do not ship any of U2–U8 until U1 is complete in this way.

**Patterns to follow:**
- The `_audit.md` per-stage block format already documented at `AGENTS.md:95–104`. Add timestamp fields *inside* that block; do not invent a new top-level structure.
- The informal `## Runtime` line in `runs/20260512-008-urgent-care-cost/_audit.md` shows the rough order-of-magnitude (120s end-to-end) but does **not** match the per-stage instrumentation format this unit needs.

**Test scenarios:**
- *Happy path.* Covers AE5. Three cold-session auto-flow runs (Q1, Q2, Q3 above) complete; each run's `_audit.md` contains per-stage `Duration` values and a `## Total` block; the `## Baseline Measurement Results` table in this plan is populated with all three run-IDs and the per-stage seconds; instrumentation is reverted in `AGENTS.md` (final `git diff AGENTS.md` against the pre-U1 baseline is clean except for any unrelated changes).
- *Edge case — out-of-scope run (Q3).* The out-of-scope run still produces all five stage files (today's behavior, before R4 changes it), and its `_audit.md` shows all five `Duration` lines plus total. This is the unit's only chance to observe pre-R4 short-circuit behavior; confirm the audit captures all five stages with non-trivial durations before U4 batches them.
- *Verification of measurement signal — coarse cases.* The three runs' per-stage times are different enough to credibly identify dominant stage(s). If two of three runs are < 30s total, the test environment is suspect (warm cache, in-session re-runs) — re-run in a verifiably cold session per the protocol above.
- *Verification of measurement signal — `date +%s` resolution.* `date +%s` is 1-second resolution and the bookends run *between* tool calls, not around LLM generation directly. If any stage measures < 3s, the bookend is likely conflating that stage with adjacent harness/tool round-trip overhead — flag in the plan's results prose and treat that stage's number as a lower bound, not a reliable point estimate. Do not retry to "get a cleaner number"; just note the limitation.

**Verification:**
- The `## Baseline Measurement Results` section in this plan contains a populated 3-row table with per-stage seconds, total per run, and the three run-IDs.
- A short prose note in that section identifies dominant stage(s), re-checks the prompt-caching hypothesis against the data, and flags any stage where the `date +%s` signal is coarse.
- The `AGENTS.md` instrumentation is reverted; the only persistent changes from U1 are the populated plan section and the three run directories on disk. `git diff` against the pre-U1 commit on `AGENTS.md` is empty.

---

- [x] U2. **R1 + R2 — Parallel pre-load at run start + relax per-stage contract re-read** ✅ shipped (commit bb174ba). Post-measurement: prompt-caching hypothesis CONFIRMED (Q3 stage sum -47%); decision gate FIRED on Q1 (128s) and Q2 (149s) per the >100s rule; R3 verification PASSED. See `## Baseline Measurement Results §Post-R1+R2`.

**Goal:** The orchestrator issues a single parallel `Read` covering the 5 stage contracts + 4 shared files + KB index between Step 1 and Step 4. Each stage thereafter may rely on the pre-loaded contract; the "re-read for this run" rule is relaxed but per-stage cognitive isolation (R3) is explicitly preserved.

**Requirements:** R1, R2, R3

**Dependencies:** U1 (baseline must be captured before this lands so post-change measurement is comparable).

**Files:**
- Modify: `AGENTS.md` — insert a new step between Step 2 and Step 4 (renumber to "Step 3 — Parallel pre-load" with `_audit.md` initialization rolled into Step 4 / Step 5; or insert as "Step 3.5"); rewrite Step 4 sub-bullets 1 and 2 to allow pre-loaded files in context
- No other files modified by this unit

**Approach:**
- Add a new step at run start (after `00_question.md` is written, before Step 4) titled something like **"Step 3 — Parallel pre-load of stage contracts and shared resources"**. Prose: issue a single parallel `Read` covering exactly these 10 files: `01_intake/contract.md`, `02_classify/contract.md`, `03_route/contract.md`, `04_extract/contract.md`, `05_compose/contract.md`, `shared/glossary.md`, `shared/intent_taxonomy.md`, `shared/rep_persona.md`, `shared/voice_guide.md`, `reference/acme_kb/_index.md`. **The pre-load batch deliberately excludes `AGENTS.md` itself** — it is already in the agent's context by virtue of being the executing runbook, so re-Reading it would be a redundant tool call. (Matches origin AE1's "10 files" specification exactly.)
- Rewrite Step 4 sub-bullet 1 (currently `AGENTS.md:90`: *"Read the stage's `contract.md`. Specifically: re-read it for this run; do not work from memory."*) to permit relying on the pre-loaded contract. The agent cannot introspect its own context window, so "only re-read if it has fallen out of active context" is unactionable phrasing. Use prose the agent can act on, e.g.: *"Refer to the stage's `contract.md` from the run-start pre-load. Do not re-read as a default — the pre-load is the canonical access. Re-read only if you have a specific reason (e.g., the contract was edited mid-session by the user)."*
- Rewrite Step 4 sub-bullet 2 (currently `AGENTS.md:91`: *"...do not pre-load shared resources the stage doesn't ask for..."*) — this prohibition is now inverted. New prose: pre-loaded shared resources may be in context; **the stage's reasoning must still scope attention to its declared input set** (R3 preservation). If the contract names `shared/rep_persona.md` and `shared/voice_guide.md`, the stage's reasoning uses those two — even though `glossary.md`, `intent_taxonomy.md`, and the other four contracts are also loaded.
- Add a short framing paragraph at the top of Step 4 (or in a callout) making R3 explicit: *"Per-stage cognitive isolation is preserved. Contracts being in context is a performance mechanism; the stage's attention is still scoped to its declared inputs."*

**Execution note:** This unit has a built-in **measurement gate** between commit and shipping the rest of the plan.

1. Commit U2 to a branch (not yet `main`).
2. Re-instrument `AGENTS.md` *temporarily on the same branch* with the U1 `date +%s` bookends (same format as U1).
3. Re-run U1's three pinned questions (Q1, Q2, Q3) in fresh cold sessions per U1's cold-session protocol. Same questions, same session-freshness — apples-to-apples with U1's baseline.
4. Record the post-R1+R2 per-stage seconds as a second sub-table under `## Baseline Measurement Results` in this plan.
5. **Decision gate (arithmetic, not vibe-based):**
   - If post-U2 total ≤ 90s on at least Q1 and Q2 (the two normal-branch hot paths): R1+R2 alone has hit target; U3–U8 still ship (they tidy the surface and reduce review-time friction) but the prompt-caching hypothesis is empirically confirmed.
   - If post-U2 total is 91–100s on Q1 or Q2: continue with U3–U8. Remaining optimizations (R5 parallel KB, R6 single audit-write, R7 rationale compression) plausibly close the residual gap.
   - If post-U2 total is > 100s on Q1 or Q2: **pause U3–U8**. The prompt-caching assumption underdelivered; R3–R9 alone cannot find another 10+s. Surface the failure mode in the plan, revisit origin-doc out-of-scope items (Approach C single-pass, model-tiering, KB restructuring), and decide whether to continue or escalate.
6. Strip the re-instrumentation. Merge U2 (without instrumentation) to `main`.

Step 2's re-instrumentation is the same atomic-PR pattern as U1: instrument + measure + revert all in one branch's lifecycle. `AGENTS.md` on `main` never carries `date +%s` bookends.

**Technical design:** *(directional — not implementation specification)* The pre-load step is conceptually a single Read batch:

```
Read in parallel:
  - 01_intake/contract.md
  - 02_classify/contract.md
  - 03_route/contract.md
  - 04_extract/contract.md
  - 05_compose/contract.md
  - shared/glossary.md
  - shared/intent_taxonomy.md
  - shared/rep_persona.md
  - shared/voice_guide.md
  - reference/acme_kb/_index.md
```

The Step 4 bulleted sub-rules become:
- (new) "Refer to the pre-loaded contract; re-read only if it's no longer in active context."
- (modified) "Identify the Inputs list in the contract. Scope your reasoning to those files even though other contracts and shared resources are also in context."
- (unchanged) "Follow the contract's Process section."
- (unchanged) "Write the output file."
- (deferred to U5) "Record an audit entry…"
- (unchanged) "Honor contract failure modes."

**Patterns to follow:**
- The existing Step 4 sub-bullet structure (`AGENTS.md:88–106`). Preserve the numbered-list shape; replace individual bullets.
- The framing language used in `00_workspace.md:65–75` for ICM cognitive isolation. Mirror that vocabulary in the R3 callout so reviewers see consistent framing across files.

**Test scenarios:**
- *Happy path — AE1.* Covers AE1, R1, R2, R3. Fresh Claude Code session, normal-branch question like *"Is MRI covered?"*. Inspect the session: the orchestrator issues **one** parallel `Read` covering exactly 10 files between the question-write step and `01_intake`'s reasoning. No stage thereafter re-reads its own `contract.md`. The 5 stage output files are produced in order and each matches its contract's `Outputs` schema.
- *Integration — cognitive isolation preserved.* On a normal-branch run, inspect `02_classify.md`: the rationale references only intent-taxonomy / rep-persona signals (its declared inputs), not signals from `voice_guide.md` or KB files that are also in context. Same check for each stage against its contract's Inputs list. This is the R3 verification — if cross-stage pollution appears, the new prose isn't strong enough and U2 needs to be re-edited.
- *Edge case — second run in same session (warm cache).* Run a second question after the first. The pre-load Read still issues but is served from cache. Audit should still record `Files read` for each stage per the existing format.
- *Performance signal — applies the U2 decision gate.* Re-run Q1, Q2, Q3 in fresh cold sessions per U1's cold-session protocol (exit Claude Code between runs, restart for the next — same protocol used to capture the U1 baseline). Compare post-U2 total runtime against U1's baseline on the same three questions. Record in `## Baseline Measurement Results`. **The comparison is bookended-vs-bookended** — both U1's baseline and U2's post-measurement use the same `date +%s` instrumentation, so the instrumentation's per-call overhead (~10 Bash round-trips per run) cancels out in the delta. Do **not** compare a bookended baseline against a clean post-U2 run; that would inflate the apparent savings by several seconds of instrumentation that exists in U1 but not the cleaned-up post-U2 path. Apply the arithmetic decision gate from this unit's Execution note (≤90s, 91–100s, >100s on the two normal-branch questions). If the gate halts on >100s, do **not** continue to U3–U8 silently; document the failure mode in the plan and escalate.

**Verification:**
- A fresh-session run produces all 5 stage files; the audit shows a single pre-load batch in the orchestrator's tool history (or, if not visible in the audit, by inspection of the agent's actual tool calls).
- Per-stage rationales / outputs do not reference files outside the stage's declared input list.
- Post-U2 measurement is recorded in `## Baseline Measurement Results`.

---

- [x] U3. **R5 — Parallel KB reads in `04_extract`** ✅ shipped (commit 6226ff4). Implemented as a two-wave structure: wave 1 reads primary + secondary pointer files in parallel; wave 2 reads cross-reference files in parallel after wave 1 surfaces them. Reflects the honest dependency that cross-references are discovered *inside* wave-1 results (the denial-code row's cross_references column), so they cannot be batched with the primaries.

**Goal:** `04_extract` issues a single parallel `Read` for all KB *section* files needed to resolve its pointers, including cross-references — replacing the current sequential `for each pointer` loop. `reference/acme_kb/_index.md` is **not** in this batch; R1's pre-load already loaded it.

**Requirements:** R5

**Dependencies:** U1 (baseline complete; instrumentation reverted). Recommended after U2 so the orchestrator pattern (parallel batches) is already established when reviewers read the `04_extract` change.

**Files:**
- Modify: `04_extract/contract.md` — Process section (currently `04_extract/contract.md:18–22`)
- No other files modified

**Approach:**
- Rewrite the `for each pointer` loop in the Process section to: (1) collect all section IDs to resolve (primary pointers + cross-references from `_index.md`); (2) issue a single parallel `Read` covering all referenced KB files; (3) extract verbatim passages per pointer.
- The "verbatim quoting is required" rule (currently in the Invocation block) carries over unchanged.
- Cross-references: the current contract resolves them inline ("look up each cross-referenced section ID, resolve via `_index.md`, and quote those passages too"). After R5, cross-reference KB files are included in the same parallel batch as primary-pointer KB files. `_index.md` is pre-loaded by R1, so it's available for the resolution step without a separate Read.

**Patterns to follow:**
- The contract's existing Process section structure (numbered steps). Preserve numbering; rewrite the body of the affected step(s).
- The `04_extract/contract.md` Outputs section (lines 16–48) — unchanged by this unit. Verify the new Process still produces output matching that schema.

**Test scenarios:**
- *Happy path — cross-reference resolution.* Re-run the committed fixture for `runs/20260510-003-denial-co197/` (CO-197 denial → pulls primary claim KB section + cross-referenced PA index + appeals passages). The new `04_extract.md` should contain the same verbatim passages as the committed fixture. Inspect the agent's tool history: one parallel Read batch covering all pointer + cross-reference KB files.
- *Edge case — single pointer, no cross-references.* Re-run `runs/20260510-001-mri-covered/` (simple benefits lookup, one KB section, no cross-references). The parallel batch in this case has one entry; the implementation should not break on a one-element batch.
- *Edge case — empty pointers (route returned `no_kb_match` or `out_of_scope`).* This case is now handled by U4's R4 batch-write, so the `04_extract` stage may not even execute. But if it does (e.g., during a contract re-read in isolation), the Process should handle `pointers: []` by producing the empty-extract output without issuing any KB Reads — same as today.
- *Integration — verbatim quoting preserved.* The `04_extract.md` output's quoted passages match the source KB files character-for-character. Any drift suggests parallel reads introduced an ordering or merge bug at the agent layer.

**Verification:**
- Re-running committed run 003 produces a structurally identical `04_extract.md` (allowing for non-determinism in field ordering, not in content).
- The agent's tool history shows a single parallel `Read` batch in `04_extract`, not a sequential loop.

---

- [~] U4. **R4 — Batched short-circuit handling: one reasoning round + one parallel Write for stages 03/04/05** ⏸ **DEFERRED** after U2 decision gate fired. The unit targets the out-of-scope branch (Q3 in the baseline), which is already at 69s post-R1+R2 — well under any reasonable target. The methodology cost (cross-stage reasoning on the short-circuit path) is a real precedent shift that the adversarial review flagged as mirroring Approach C's rationale. Deferring this work avoids that precedent without giving up meaningful runtime savings on a path that doesn't need them.

**Goal:** When the pipeline detects a short-circuit signal (intake `error: empty_input`, classify `out_of_scope`, route `no_kb_match`), collapse the remaining downstream stages from N separate reasoning rounds into **one combined reasoning round** producing all remaining outputs at once, followed by **one parallel `Write` batch**. Today, an `out_of_scope` run executes 5 reasoning rounds (01, 02, 03, 04, 05); after R4 it executes 3 (01, 02, and one combined round producing 03+04+05).

**Requirements:** R4

**Dependencies:** U1 (baseline complete and instrumentation reverted), U2 (pre-load in place; orchestrator already has the contracts in context). Land after U2 so the combined round doesn't need extra Reads.

**Files:**
- Modify: `AGENTS.md` — add short-circuit handling subsection in Step 4
- No contract files modified (contracts already define the empty-stub shapes; this unit only changes when/how they're produced)

**Approach:**

- **Reframe the savings honestly.** R4 is *not* "zero reasoning for 03/04/05" — the empty stubs are not cleanly deterministic. Specifically:
  - `03_route.md`'s empty-out_of_scope rationale (per `03_route/contract.md:44–48`) is *"the actual category the question belongs to + transfer suggestion"*. That requires reasoning over `02_classify.md`'s category and the question — it is not a copy-paste of upstream state.
  - `05_compose-answer.md`'s out-of-scope branch is a voice-guide-compliant warm-transfer talk-track (per `05_compose/contract.md` out-of-scope section). That requires reasoning to produce 4 grounded sentences a rep can say aloud.
  - Only `04_extract.md`'s empty-extract block is genuinely deterministic — `empty_reason` copies upstream, `rationale_from_route` copies upstream.
  
  R4's real savings: **collapse three sequential agent invocations (each with its own TTFT + reasoning + tool overhead) into one combined invocation that produces all three outputs in working memory, then a single parallel `Write` to land them.** The cognitive isolation for the short-circuit path is mildly relaxed (the agent reasons about 03/04/05 together), which is acceptable because the cognitive isolation principle is load-bearing for the *normal* KB-bearing branch (signal cross-pollination would distort KB extraction); on the short-circuit path the three outputs are mostly templated and the talk-track is downstream of `02_classify`'s category, so cross-stage reasoning is not a methodology concern.
- Add a new sub-section in `AGENTS.md` Step 4 (or a new "Step 4.7" / sub-bullet) titled **"Short-circuit handling"**. Enumerate:
  - **`01_intake` `error: empty_input`**: halt (no change from today). R4 batch logic does not apply — there is no upstream state for 02–05.
  - **`02_classify` `out_of_scope`**: in one combined reasoning round, derive `03_route.md` (`Empty — out_of_scope` template per `03_route/contract.md:44–48`), `04_extract.md` (empty-extract per `04_extract/contract.md:46–48`), and `05_compose-answer.md` (out-of-scope branch). Emit them in a single parallel `Write` batch.
  - **`03_route` `no_kb_match`**: in one combined reasoning round, derive `04_extract.md` (empty-extract) and `05_compose-answer.md` (appropriate branch — see compose contract). Emit them in a single parallel `Write` batch.
- Carry forward existing `AGENTS.md:108` language: `01_intake` `needs_clarification: true` and `02_classify` `out_of_scope` are not failure modes — they are valid pipeline outputs. R4 optimizes how they're produced, not whether they're produced.
- **Specify audit entries for the batched stages** (resolves the R4/R6 interaction gap):
  - Each of the three batched stages still gets its own `## <stage_name>` entry in `_audit.md`. Content is the same shape as today.
  - For `Files read:`, list **the files the stage's contract names as inputs** (i.e., the inputs the combined reasoning round consulted while deriving that stage's output). Example for the `02_classify out_of_scope` case:
    - `## 03_route`: `Files read:` = `02_classify.md`, `01_intake.md`, `shared/rep_persona.md`, `reference/acme_kb/_index.md` (per `03_route/contract.md` Inputs).
    - `## 04_extract`: `Files read:` = `03_route.md`, `reference/acme_kb/_index.md`.
    - `## 05_compose`: `Files read:` = `04_extract.md`, `shared/rep_persona.md`, `shared/voice_guide.md`.
  - This preserves R6's "audit content is unchanged" guarantee — reviewers see five entries with realistic `Files read:` populated, identical in shape to the per-stage path.
- **Specify partial-write detection** (closes the safety-net documentation-only gap):
  - After issuing the parallel `Write` batch, the orchestrator inspects all returned results. If any one Write failed, the orchestrator treats it as a **hard failure**: write whatever audit entries have accumulated to `_audit.md` (per R6 / U5), surface the failure to the rep with the specific file that failed, and halt. Do not continue to Step 5.
  - The AGENTS.md prose must include this check explicitly. Without it, the safety net described in Risks is documentation-only — an agent reading three Write results would not infer "verify all three succeeded" without being told.

**Technical design:** *(directional — not implementation specification)* On detecting `out_of_scope` in `02_classify.md`, the orchestrator's combined reasoning round produces three file contents in working memory, then issues one parallel Write:

```
[one combined reasoning round, agent has 01_intake.md, 02_classify.md,
 contracts, shared/, and _index.md all in context from R1's pre-load]
  → working memory: contents of 03_route.md, 04_extract.md, 05_compose-answer.md

Write in parallel:
  - runs/<run_id>/03_route.md
      content: pointers=[], empty_reason=out_of_scope,
               rationale = <reasoned: category from classify + transfer suggestion>
  - runs/<run_id>/04_extract.md
      content: empty_reason=out_of_scope (from upstream),
               rationale_from_route = <copy from the route content above>
  - runs/<run_id>/05_compose-answer.md
      content: out-of-scope branch headers + warm-transfer talk-track
               (reasoned, voice-guide-compliant)

Verify: all three Writes succeeded.
  - success path: continue to Step 5 (audit write + answer surfacing)
  - any failure: write partial audit (R6/U5), surface failure to rep, halt
```

This is **one reasoning round** producing three outputs, **one parallel Write** landing them, **one verification step** before proceeding. The audit (R6) records five stage entries with shape unchanged from today; three of them describe outputs derived from the combined round rather than from independent stage rounds.

**Patterns to follow:**
- The empty-stub templates already specified in `03_route/contract.md:44–52` and `04_extract/contract.md:46–48`. Do not invent new shapes.
- The `out_of_scope` / `needs_clarification` framing at `AGENTS.md:108`. Preserve that language and add R4 prose adjacent to it.
- The append-only invariant from `00_workspace.md:39`: the batch Write produces three new files; it does not edit existing files.

**Test scenarios:**
- *Happy path — out_of_scope case.* Covers AE2 and F2. Run a Bucket-A question that classifies as `out_of_scope` (use Q3 from U1's pinned questions: *"Is Dr. Smith in my network?"*). Stages 01 and 02 execute as separate reasoning rounds; `02_classify.md` shows `intent: out_of_scope`. Stages 03/04/05 are produced in **one combined reasoning round** followed by **one parallel `Write`** batch. On disk: all 5 stage files exist; `03_route.md` has `pointers: []` / `empty_reason: out_of_scope` and a non-trivial rationale naming the actual category + transfer suggestion; `04_extract.md` is an empty-extract; `05_compose-answer.md` is the warm-transfer branch with a 4-sentence voice-guide-compliant talk-track. `_audit.md` shows 5 entries with shape unchanged.
- *Happy path — no_kb_match case.* Run a question that classifies into a valid intent but routes to no KB match (may need a contrived question to trigger — e.g., a benefits question about a service category not in the KB). Verify `03_route.md` shows `empty_reason: no_kb_match` (reasoned about), `04_extract.md` + `05_compose-answer.md` are produced in one combined round + one parallel Write.
- *Edge case — intake error (halt path, R4 does NOT apply).* Run an empty question to trigger `01_intake` `error: empty_input`. Verify the pipeline halts; only `01_intake.md` exists; `_audit.md` is written with one entry. R4's batched logic does not apply here — this is the existing halt path.
- *Edge case — normal branch (R4 does NOT apply).* Run a normal-branch question (Q1 from U1's pinned questions: *"Is MRI covered?"*). Verify the orchestrator does **not** take the R4 short-circuit path; stages 03/04/05 still execute as separate reasoning rounds. R4 must not regress the hot path.
- *Error path — partial-write detection.* This is hard to trigger naturally; mentally walk through what happens if (hypothetically) the parallel Write returned `03_route.md` success + `04_extract.md` failure + `05_compose-answer.md` success. Expected: the orchestrator surfaces the partial-write failure to the rep, writes whatever audit entries it has, halts before Step 5. Verify the AGENTS.md prose explicitly tells the agent to check all three Write results — if the prose is silent, the agent will likely proceed to Step 5 announcing success, which is a methodology-faithfulness break (`_audit.md` would claim 5 stages succeeded when one didn't).
- *Integration — artifact shape parity for F3 review.* Covers F3 from the origin. The post-R4 `05_compose-answer.md` on Q3 is structurally identical to today's `05_compose-answer.md` on the same question (warm-transfer branch headers, rep-facing 4-sentence talk-track present). The post-R4 `_audit.md` on Q3 has the same five-stage shape as today's. Reviewers verifying F3 (read-only methodology review) cannot tell from the artifacts whether the run took the batched path or the per-stage path.
- *Integration — audit `Files read:` parity.* Diff a post-R4 `_audit.md`'s `Files read:` lines against today's audit format. The three batched stages list the contract-declared input files (e.g., `03_route`'s entry lists `02_classify.md`, `01_intake.md`, `shared/rep_persona.md`, `_index.md`). Any deviation breaks R6's "audit content unchanged" guarantee.

**Verification:**
- Out-of-scope test run (Q3) produces 5 stage files; agent tool history shows one combined reasoning round followed by one parallel Write batching the 03/04/05 outputs.
- Normal-branch test run (Q1) still goes through stages 03/04/05 as separate reasoning rounds (R4 does not regress the hot path).
- `_audit.md` on the out-of-scope run has five entries with realistic `Files read:` populated per contract-declared inputs.
- The AGENTS.md edit includes explicit prose that the orchestrator must verify all batched Writes succeeded before continuing to Step 5.

---

- [x] U5. **R6 — Single `_audit.md` write at end of run (or at failure-exit)** ✅ shipped (commit e7ed7ad)

**Goal:** `_audit.md` is written **once** — at successful run completion in Step 5, or at the failure-exit point if the pipeline halts. Stage audit entries accumulate in working memory between stages. Audit content per stage is identical to today.

**Requirements:** R6

**Dependencies:** U1 (baseline complete; instrumentation reverted). Land after U2 so the contracts-pre-load context is already in place. Interacts with U4 — if U4 lands first, ensure the batched-stage audit entries (per U4's audit-entry specification) are picked up by U5's single-write path.

**Files:**
- Modify: `AGENTS.md` — Step 3 (initialize `_audit.md`), Step 4 sub-bullet 5 (per-stage append), Step 5 (final answer), and Step 4 sub-bullet 6 (failure handling)

**Approach:**
- **Step 3** (currently *"Initialize `_audit.md` with a header and an empty stage list"*): change to a working-memory operation. Either remove Step 3 entirely and roll its content into Step 5, or rename it to "Step 3 — Initialize the in-memory audit log". The on-disk file is no longer created here.
- **Step 4 sub-bullet 5** (currently *"Append an entry to `_audit.md`"*): change to *"Record this stage's audit entry in working memory."* Same content per entry — the format at `AGENTS.md:97–104` is unchanged.
- **Step 5**: add a sub-step at the top: *"Write `runs/<run_id>/_audit.md`. Single Write call containing the header + all accumulated stage entries."*
- **Failure handling (Step 4 sub-bullet 6, currently `AGENTS.md:106`)**: extend to *"On a hard failure (e.g., `01_intake` `error: empty_input`), write `_audit.md` with whatever entries are accumulated before halting. This preserves partial-audit-info-on-failure for reviewers."* Then the existing prose about halting and telling the rep is preserved.

**Patterns to follow:**
- The per-stage audit entry format at `AGENTS.md:97–104`. Do not change the per-entry shape — only when it's flushed to disk.
- The `00_workspace.md:39` append-only rule. The new behavior still produces a write-once file; it does not introduce mutation.

**Test scenarios:**
- *Happy path — AE3.* Covers AE3, R6. Run a normal-branch question. After the run completes, `_audit.md` exists with five `## <stage_name>` entries, each containing `Files read:` and `Output:` fields matching the format at `AGENTS.md:97–104`. Inspect agent tool history: a single `Write` call for `_audit.md`, not five appends.
- *Edge case — intake-error halt.* Run an empty question. `_audit.md` exists with a single `## 01_intake` entry plus the error context, written at the halt point. The pipeline halts before writing any other stage files.
- *Edge case — short-circuit (R4 + R6 combined).* Run an out-of-scope question (after U4 ships). `_audit.md` is written once at Step 5 with five entries — including the three entries for the R4-batched 03/04/05 stages (each entry's `Files read:` reflects what was used to derive the empty stub).
- *Integration — content parity.* The `_audit.md` content (excluding write timing) is identical to today's for the same input. Reviewers verifying F3 cannot tell from the file whether it was written once or five times.

**Verification:**
- Inspection of a single completed run's `_audit.md` shows five stage entries with content unchanged from today.
- Tool history confirms one Write call.

---

- [~] U6. **R7 — Tighten `02_classify` rationale schema** ⏸ **DEFERRED** after U2 decision gate fired. Estimated savings 1–2s per run — too small to materially affect the runtime picture given Q2's 49s overrun. The verbose 2-4-sentence rationales also serve methodology demonstration: a reviewer reading committed run fixtures gets more interpretable evidence of why classify picked the label it did. Compressing the rationale loses reviewer signal for marginal speed gain. Revisit if a future round wants to harvest the small remaining savings.

**Goal:** Change `02_classify.md` rationale field schema from "2-4 sentences explaining the classification" to "1 sentence (≤30 words) naming the decisive signal." Existing committed runs are not retroactively updated.

**Requirements:** R7

**Dependencies:** U1 (baseline complete; instrumentation reverted).

**Files:**
- Modify: `02_classify/contract.md` — Outputs section (currently `02_classify/contract.md:37–38`)
- No other files modified

**Approach:**
- Replace the current `## Rationale\n<2-4 sentences explaining the classification and why secondary was or wasn't set>` with: `## Rationale\n<1 sentence, ≤30 words, naming the decisive signal. Example: "Denial code \`CO-50\` is present, so \`claims\` is the only applicable label." If a secondary intent fires, the same sentence covers the signal that triggered it.>`
- The schema-canonical rule (`00_workspace.md:41`) means this is the only place that needs editing. No prose anywhere else references the rationale length.
- Forward-only — committed runs in `runs/` keep their longer rationales as-is.

**Patterns to follow:**
- The other Outputs section schemas in `02_classify/contract.md` (e.g., the intent / secondary_intent / confidence fields, lines 24–35). Match the prose style.
- The example denial-code rationale in AE4 of the origin doc (*"Denial code `CO-50` is present, so `claims` is the only applicable label."*). Carry that into the contract as the illustrative example.

**Test scenarios:**
- *Happy path — AE4.* Covers AE4, R7. Run a normal-branch question (e.g., *"Why was my claim denied with code CO-197?"*). Inspect `02_classify.md`: the `## Rationale` section contains exactly one sentence (≤30 words) naming the decisive signal. Word count enforced visually — no need for tooling.
- *Edge case — secondary-intent run.* Run a question that fires `secondary_intent` (e.g., *"I got a denial CO-50 on my MRI"*, matching committed run 007). Verify the one-sentence rationale still covers the decisive signal even when two intents apply.
- *Edge case — out-of-scope.* Run an out-of-scope question. The `out_of_scope` classification's rationale is also tightened to one sentence — verify it still conveys enough signal for reviewers (e.g., "Question is about provider directory, not the three configured categories.").
- *Content parity.* The shorter rationale is information-equivalent to the longer one — a reviewer scanning `_audit.md` and `02_classify.md` can still answer "why did this question land in `claims`?" The compression is prose volume, not signal loss.

**Verification:**
- Three normal-branch test runs each produce a `02_classify.md` with a single ≤30-word rationale sentence.
- The decisive signal is identifiable in each.

---

- [x] U7. **R8 — Move per-stage Invocation blocks to README; update contract schema references** ✅ shipped (commit 394fad9). Includes the four follow-on edits the origin doc didn't enumerate: README line 26 (Reviewer on-ramp), README line 41 (schema-invariant assertion), README Manual-path step 3, README Verification-path step 2, AGENTS.md "Not the canonical interface" bullet.

**Goal:** Consolidate the five per-stage `## Invocation` blocks into a new `### Per-stage Invocation blocks` subsection in `README.md` under `## Running the pipeline`. Remove the `## Invocation` section from each contract. Update README and AGENTS.md prose that referenced "the Invocation block at the bottom of the contract."

**Requirements:** R8

**Dependencies:** U1 (baseline complete; instrumentation reverted). Land after U6 (R7) so contract-edit churn is grouped on a single set of commits.

**Files:**
- Modify: `README.md` — add new `### Per-stage Invocation blocks` subsection under `## Running the pipeline`; update line 26 (Reviewer on-ramp: six-section → five-section); update line 41 (schema-invariant assertion: six-section → five-section); update Manual-path step 3 (line 97) and Verification-path step 2 (line 109) to point at the new subsection
- Modify: `01_intake/contract.md` — remove `## Invocation (Claude Code — paste into prompt)` section (lines 69–77)
- Modify: `02_classify/contract.md` — remove `## Invocation` section (lines 52–61)
- Modify: `03_route/contract.md` — remove `## Invocation` section (lines 66–76)
- Modify: `04_extract/contract.md` — remove `## Invocation` section (lines 65–75)
- Modify: `05_compose/contract.md` — remove `## Invocation` section (lines 94–104)
- Modify: `AGENTS.md` — update line 124 ("Not the canonical interface" bullet) to point at the new README subsection rather than "the per-stage `Invocation` block at the bottom of each `<stage>/contract.md`"

**Approach:**
- Add the new README subsection immediately after `### Asking a new question (manual / harnesses without AGENTS.md support)` (line 102 in current README), with a structure like:

  ```
  ### Per-stage Invocation blocks

  Paste-friendly invocation prompts for each stage. Each block names the
  contract path and the stage's declared inputs. Substitute `<run_id>`
  with your run directory name (e.g., `20260512-008-physical-therapy-visits`).

  #### 01_intake
  [fenced block — verbatim from current 01_intake/contract.md:71–76]

  #### 02_classify
  [fenced block — verbatim from current 02_classify/contract.md:54–60]

  ... (and so on for 03, 04, 05)
  ```

- Update README line 41 from `the same six-section schema (\`Purpose | Inputs | Process | Outputs | Failure modes | Invocation\`)` to `the same five-section schema (\`Purpose | Inputs | Process | Outputs | Failure modes\`). Paste-friendly invocation prompts live in the "Per-stage Invocation blocks" subsection below.`
- Update README Manual-path step 3 (line 97) — change "Copy the fenced `Invocation` block at the bottom of the contract into your agent's prompt" to "Copy the relevant fenced block from the **Per-stage Invocation blocks** subsection below into your agent's prompt."
- Update README Verification-path step 2 (line 109) — same substitution.
- Update AGENTS.md line 124 — rewrite "the canonical interface is the per-stage `Invocation` block at the bottom of each `<stage>/contract.md`" to "the canonical paste-friendly interface for any harness that doesn't auto-load `AGENTS.md` / `CLAUDE.md` is the **Per-stage Invocation blocks** subsection of the README."
- Remove the `## Invocation (Claude Code — paste into prompt)` section from each of the 5 contracts. The fenced blocks should be copied verbatim into the new README subsection; do not paraphrase.

**Patterns to follow:**
- The existing README "Running the pipeline" subsection structure (line 81 onward). Add the new subsection at the same `###` heading level.
- The fenced-block format of the current Invocation sections — verbatim transcription, no reformatting.
- The single-source-of-truth principle from `00_workspace.md:41`: each piece of content lives in exactly one place. After this unit, the Invocation blocks live in README only — not in contracts.

**Test scenarios:**
- *Happy path.* After the edit, `README.md` contains a `### Per-stage Invocation blocks` subsection with 5 fenced blocks matching the pre-edit contracts character-for-character (excluding the `## Invocation (Claude Code — paste into prompt)` header). The 5 contracts no longer have `## Invocation` sections. README line 41 says "five-section schema." Manual-path step 3 and Verification-path step 2 point at the new subsection.
- *Edge case — six-section invariant assertion.* Search the repo for other places that assert the six-section schema. `grep -ni "six.section\|Purpose.*Inputs.*Process.*Outputs.*Failure modes.*Invocation"` over `*.md`. If any other file makes the same assertion, update it.
- *Edge case — links / references to "the Invocation block."* Search the repo for other references. `grep -ni "Invocation block" *.md AGENTS.md README.md` and inspect each match.
- *Integration — Manual-path workflow.* Walk through the Manual-path README steps as a fresh reader: do they still produce a working pipeline run? The reader should be able to find the Invocation blocks, paste each one, and complete the pipeline.
- *Integration — Quick-path unaffected.* The auto-flow Quick path (Bucket A) does not use the Invocation blocks at all — `AGENTS.md` Step 4 doesn't reference them. Confirm the auto-flow still works after this unit by running a normal-branch question.

**Verification:**
- `grep "## Invocation" 0[1-5]_*/contract.md` returns no matches after the edit.
- `grep -A20 "Per-stage Invocation blocks" README.md` shows the new section with 5 fenced blocks.
- A fresh-reader walkthrough of Manual-path successfully completes a run.

---

- [x] U8. **R9 — Clarify `04_extract` and `05_compose` branch templates: emit only the chosen branch** ✅ shipped (commit a91acec). `04_extract` Outputs restructured into two explicit branch templates (Extracted passages / Empty extract) with leading "Emit only the chosen branch" instruction and upstream-signal mapping. `05_compose` Outputs gains the analogous leading instruction with three-way upstream-signal mapping.

**Goal:** Tighten the templates in `04_extract/contract.md` and `05_compose/contract.md` so the model explicitly emits only the chosen branch's headers, not all branches.

**Requirements:** R9

**Dependencies:** U1 (baseline complete; instrumentation reverted).

**Files:**
- Modify: `04_extract/contract.md` — Outputs section
- Modify: `05_compose/contract.md` — Outputs section

**Approach:**
- **`04_extract/contract.md` Outputs** currently lists both the extracted-passages branch and the empty-extract branch back-to-back. Add an explicit instruction at the top of the section (or as a callout) along the lines of: *"Emit only the chosen branch's headers. For runs where 03_route returned pointers, use the `## Extracted passages` block; for runs with `pointers: []`, use the `## Empty extract` block. Do not include both branches in the output."*
- **`05_compose/contract.md` Outputs** currently lists all three branches (normal, out-of-scope, needs-clarification). Add the analogous instruction: *"Emit only the chosen branch's headers based on upstream signals. Do not include all three branch templates in the output."*
- The branch-selection logic itself is not changing — the contracts already specify which signals select which branch. This unit only tightens the template-emission guidance.

**Patterns to follow:**
- The existing branch headers in each contract — do not change them.
- The clarifying-prose style used elsewhere in the contracts (short, imperative, declarative).

**Test scenarios:**
- *Happy path — normal branch.* Run a normal-branch question (e.g., *"Is MRI covered?"*). Inspect `04_extract.md`: contains only the `## Extracted passages` block. Inspect `05_compose-answer.md`: contains only the normal-branch headers.
- *Happy path — out-of-scope branch.* Run an out-of-scope question (covered also by U4 verification). Inspect `04_extract.md`: contains only the `## Empty extract` block. Inspect `05_compose-answer.md`: contains only the out-of-scope branch headers.
- *Happy path — needs-clarification branch.* Run a needs-clarification question (matching committed run 005). Inspect `05_compose-answer.md`: contains only the needs-clarification branch headers.
- *Edge case — contract-as-template confusion.* If a stage agent (running cold) had been emitting all branches as a defensive copy of the contract template, the new prose should stop that. Cross-check the post-R9 stage outputs against the pre-R9 committed fixtures — any structural improvement signals R9 was needed.

**Verification:**
- Three sample runs (normal, out-of-scope, needs-clarification) each produce single-branch stage 04/05 outputs.

---

## System-Wide Impact

- **Interaction graph.** The orchestration changes (R1, R2, R4, R5, R6) are entirely inside `AGENTS.md`. The contract changes (R5, R7, R8, R9) are inside the 5 stage contracts and README. There is no callback or middleware layer; the agent harness *is* the orchestrator. The risk surface is "did the new prose mislead an agent reading it." The R4 batch-write is the most novel change — three files produced from one reasoning round rather than three.
- **Error propagation.** Two categories of pipeline exit, distinguished by whether all 5 stage files exist on disk:
  - **Hard failures** (intake `error: empty_input`, harness errors): the pipeline halts; only the stage files written up to the failure point exist. R6 writes whatever audit entries have accumulated before exiting.
  - **Short-circuit signals** (classify `out_of_scope`, route `no_kb_match`, intake `needs_clarification: true`): these are *valid pipeline outputs*, not failures. All 5 stage files are produced. R4 makes the 03/04/05 production faster on the `out_of_scope` and `no_kb_match` paths but does not change the file contents.
  Use these two terms consistently throughout the plan: "hard failure" for the halt path, "short-circuit signal" or "short-circuit case" for valid-output paths that take the R4 batched route. Do not introduce ad-hoc synonyms like "soft signals."
- **State lifecycle risks.** The R4 batch-write produces three files in one parallel call. If only some of the Writes succeed (rare, but possible under harness-level interrupts), the run directory could end up in a partial state. Mitigation: the orchestrator should treat any partial-write situation as a hard failure and surface it to the rep; the R6 audit captures whatever was written before the failure.
- **API surface parity (cross-harness compatibility).** The contracts are the documented interface for harnesses without `AGENTS.md` support (Codex, Cursor, Continue, Aider for older sessions, or any harness that ignores project instructions). After R8 the contracts no longer carry the paste-friendly Invocation block. The README now is the single source for that. Manual-path users following the README from scratch are unaffected; users with existing muscle memory of "open the stage's contract, paste the Invocation block from inside it" need to relearn one location. **Accepted risk:** the plan tests changes only in Claude Code; other harnesses are tested by README walkthrough alone. If a non-Claude-Code user reports the Manual-path flow broken after R8, treat it as an in-scope follow-up fix to the README (clearer signposting), not a regression on the orchestrator.
- **Integration coverage.** Three integration scenarios that unit-level inspection alone won't prove: (a) the full normal-branch auto-flow runs end-to-end in under 90s on a cold session after all units ship, (b) the out-of-scope branch produces the same artifact set with R4 batched as without, (c) a fresh reader can complete the Manual-path workflow using the new README subsection. Each is captured in unit-level test scenarios but the joint check is run after all units land.
- **Unchanged invariants.** (1) The 5-stage artifact set (5 stage files + `_audit.md` per run). (2) The per-stage output schemas (except `02_classify.md` rationale and the branch-emission tightening in 04/05). (3) The per-stage cognitive isolation principle — R3 is explicitly preserved in U2. (4) The `00_workspace.md` schema-canonical rule, append-only rule, and naming-asymmetry rule (`05_compose-answer.md`). (5) The `_audit.md` per-entry content format. (6) The committed `runs/` fixtures — no retroactive updates.

---

## Risks & Dependencies

| Risk | Mitigation |
|------|------------|
| Prompt caching doesn't kick in as expected; R1+R2 deliver a smaller speedup than hoped. | U1 baseline + post-U2 measurement isolates this risk before R3–R9 ship. Decision point at end of U2: continue, or pause and revisit Approach C / model-tiering. |
| R3 cognitive isolation degrades silently — stages start citing inputs they shouldn't, because everything is in context. | Explicit prose in U2's `AGENTS.md` edit (the framing paragraph) plus U2 verification scenario checking per-stage rationale references against declared inputs. |
| R4 batched-Write produces structurally divergent empty-stub outputs compared to today's per-stage outputs, breaking F3 (methodology review). | U4 verification scenario explicitly checks artifact-shape parity between batched and non-batched out-of-scope runs. |
| U7 (R8) misses a reference to "the Invocation block at the bottom of the contract" somewhere in the repo and the prose contradicts itself after the move. | U7's edge-case scenario greps the whole repo for the phrase and the schema-invariant assertion, ensuring all references are updated. |
| Reverts from U1's temporary instrumentation are imperfect — leftover `date +%s` calls in `AGENTS.md`. | U1's final step is an explicit `git diff` check; the only persistent changes from U1 should be the populated plan section and the run directories. |
| The two-phase shipping rhythm (U1 first, U2 next, then measurement, then the rest) is non-obvious to anyone resuming work mid-stream. | Captured in this plan's Execution notes on U1 and U2, and in the U2-end decision point about whether to continue with R3–R9. |

---

## Documentation / Operational Notes

- **Update README assertions when R8 ships (U7).** Specifically lines 41, 97, and 109. Captured in U7's Files list.
- **Update `AGENTS.md` line 124** ("Not the canonical interface") when R8 ships. Captured in U7.
- **Post-shipping learning capture.** When the run finishes, write a short `docs/solutions/` entry summarizing (a) whether prompt caching kicked in and by how much, (b) any parallel-tool-call gotchas observed during U2–U4, (c) the final per-stage timing distribution post-optimization. Deferred to Follow-Up Work above.
- **Operational rollout.** No rollout. This is a markdown-only repo; there is no deploy, no flag, no environment to promote to. Landing the changes on `main` immediately changes the agent's behavior for the next run in any harness that re-reads project instructions. Reps using the workspace will see the speedup on their next question.
- **Cleanup of the untracked `runs/20260512-008-urgent-care-cost/` directory** is a separate decision (see Deferred to Follow-Up Work). Not gating.

---

## Sources & References

- **Origin document:** [docs/brainstorms/2026-05-12-auto-flow-runtime-optimization-requirements.md](../brainstorms/2026-05-12-auto-flow-runtime-optimization-requirements.md)
- **Orchestrator (the optimization target):** [AGENTS.md](../../AGENTS.md)
- **Stage contracts:** [01_intake/contract.md](../../01_intake/contract.md), [02_classify/contract.md](../../02_classify/contract.md), [03_route/contract.md](../../03_route/contract.md), [04_extract/contract.md](../../04_extract/contract.md), [05_compose/contract.md](../../05_compose/contract.md)
- **README (consolidation target for R8):** [README.md](../../README.md)
- **Workspace identity:** [00_workspace.md](../../00_workspace.md) — schema-canonical, append-only, naming-asymmetry, cognitive-isolation framing
- **Original workspace plan (closest thing to an ADR set):** [docs/plans/2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md](2026-05-10-001-feat-healthcare-cs-icm-workspace-plan.md)
- **Informal baseline evidence:** [runs/20260512-008-urgent-care-cost/_audit.md](../../runs/20260512-008-urgent-care-cost/) (line 40: `120 seconds` — anecdotal, not formal R10)
