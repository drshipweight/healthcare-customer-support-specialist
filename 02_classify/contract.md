# `02_classify` — Contract

## Purpose

Pick the single best `primary_intent` for the question structured by `01_intake`. Optionally set `secondary_intent` when two labels apply with **full entities present**. Always pass through `needs_clarification` and `missing_entities` from intake — even when intake flagged the question as needing clarification, downstream stages still need a best-guess intent so the talk-track can name the right shelf.

## Inputs

- `runs/<run_id>/01_intake.md` — schema canonical in `01_intake/contract.md`.
- `shared/intent_taxonomy.md` — the four labels, their definitions, the two-gap distinction, and disambiguation rules.
- `shared/rep_persona.md` — context on who the talk-track audience is (informs which intent gives the rep the most actionable section).

## Process

1. Read `01_intake.md`. Note the cleaned question, the entities, the rep's "what they want to know" restatement, and the `needs_clarification` flag.
2. Read `shared/intent_taxonomy.md`. Match the question against the per-label definitions.
3. Decide `primary_intent`:
   - Use the taxonomy's preference rules when one label dominates (specific denial code → `claims`; drug/CPT + "PA" → `prior_auth`; cost-share framing → `benefits`).
   - When no label fits at all, set `primary_intent: out_of_scope`.
   - When `needs_clarification` is true in intake, still emit the best-guess `primary_intent` — do NOT set `out_of_scope` for this case. "Vague within a covered category" is not the same as "outside categories."
4. Decide `secondary_intent`:
   - Set only when two labels both apply AND `needs_clarification` is false (i.e., entities are present for both).
   - Do NOT set when entities are missing — that's an intake-level clarification problem, not multi-intent.
5. Write a free-form `rationale` explaining the decision.

## Outputs

Write `runs/<run_id>/02_classify.md` with the following structure:

```markdown
# 02_classify — <run_id>

## Classification
primary_intent: <benefits | claims | prior_auth | out_of_scope>
secondary_intent: <one of the above | none>

## Rationale
<2-4 sentences explaining the classification and why secondary was or wasn't set>

## Passed through from intake
needs_clarification: <true | false>
missing_entities: [<list>] | none
```

This file is the canonical I/O contract for `03_route`. Downstream stages read it by path only.

## Failure modes

- **No label fits** → `primary_intent: out_of_scope`, rationale explains.
- **Intake produced an error stub** (no entities, `error: empty_input`) → write `02_classify.md` with `error: upstream_empty` and stop. No further stages run.

## Invocation (Claude Code — paste into prompt)

```
Read 02_classify/contract.md and follow it. Inputs:
- runs/<run_id>/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md

Produce runs/<run_id>/02_classify.md per the Outputs schema in the contract.
```
