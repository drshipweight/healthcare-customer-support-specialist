# Conformance verification — run 20260512-001-mri-covered, stage 02_classify

**Re-run date.** 2026-05-12
**Agent.** Claude Opus 4.7 (1M context), invoked via Claude Code, following `02_classify/contract.md` verbatim.
**Inputs used.**
- `runs/20260512-001-mri-covered/01_intake.md`
- `shared/intent_taxonomy.md`
- `shared/rep_persona.md`
**Output produced.** `verifications/2026-05-12-claude-opus-4-7-02_classify.md` in this run directory.
**Compared against.** `runs/20260512-001-mri-covered/02_classify.md` (the committed fixture for this run).

---

## Comparison: re-run vs. committed fixture

| Field | Committed fixture | Re-run | Conforms? |
|---|---|---|---|
| `primary_intent` | `benefits` | `benefits` | ✓ exact match |
| `secondary_intent` | `none` | `none` | ✓ exact match |
| `needs_clarification` (passthrough) | `false` | `false` | ✓ exact match |
| `missing_entities` (passthrough) | `none` | `none` | ✓ exact match |
| Output schema (title heading, `Classification` section with two fields, `Rationale` section, `Passed through from intake` section) | present | present | ✓ exact match |
| Rationale present and substantive | yes | yes | ✓ same section, different exact phrasing (expected) |

## Interpretation

Per the README, this is a **conformance test, not an equivalence test**. The re-run must produce the same structured fields and arrive at the same classification decision; rationale wording is free to vary between runs (LLM output isn't deterministic). Both conditions hold. The `02_classify` stage behaves as documented for this input under the post-update process (parallel pre-load, two-wave extract, end-of-run audit write — none of which `02_classify` itself depends on, but which were the material process changes that motivated this re-run).

## What this catches and what it doesn't

**Catches.**
- Schema drift — if the contract were edited but the committed fixture wasn't, the re-run would expose the gap.
- Classification-logic regressions — if a future edit to `shared/intent_taxonomy.md` accidentally flipped a preference rule, the re-run's `primary_intent` would diverge from the fixture.
- Entity-passthrough breaks — if a downstream pipeline edit changed how intake passes `needs_clarification` / `missing_entities` to classify, the re-run would show it.

**Doesn't catch.**
- Subtle rationale-quality regressions — a re-run can produce a thin or wrong-reason rationale that still arrives at the right label. The check is on the *decision*, not the *quality of reasoning*.
- Behavior on cases not present in this fixture — each run is its own assertion. To verify the full pipeline, additional re-runs over additional stages and runs are needed; the recipe is the same.

## Why only one stage / one run is captured here

This file is a proof-of-method, not a full test suite. It demonstrates that a re-run produces a fixture-compatible output, validating the conformance claim in the README. Extending to all five stages on all five runs is a mechanical exercise that follows the same recipe documented in the README's "How to step the pipeline manually" section.

## Reproducing

```
Read 02_classify/contract.md and follow it. Inputs:
- runs/20260512-001-mri-covered/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md

Produce a new 02_classify.md per the Outputs schema in the contract.
Save the result to runs/20260512-001-mri-covered/verifications/<date>-<agent>-02_classify.md
and compare structurally to runs/20260512-001-mri-covered/02_classify.md.
```
