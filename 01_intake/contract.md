# `01_intake` — Contract

## Purpose

Take the rep's verbatim `00_question.md` and produce a structured representation of what the member asked: cleaned question text, extracted entities, a one-line restatement of the question's intent, and — when the question is too vague to fully ground its intent — a `needs_clarification` flag with a list of missing entities.

This stage handles the only step where free-text member language enters the pipeline. Every downstream stage relies on `01_intake.md` being structured.

## Inputs

- `runs/<run_id>/00_question.md` — verbatim question typed by the rep. Format per `00_workspace.md`.
- `shared/glossary.md` — healthcare term definitions (so the agent recognizes drug names, CPT codes, denial codes, cost-share terms).

## Process

1. Read `00_question.md`. If it has the optional `> Context:` blockquote, treat that context as part of the question — the rep is telling the system what they already know.
2. Identify entities, drawing on `shared/glossary.md`:
   - **Drug names** (e.g., "Ozempic", "Lipitor", "Humira").
   - **Service names** (e.g., "MRI", "specialist visit", "physical therapy").
   - **CPT / HCPCS codes** if present (e.g., "72148").
   - **Denial codes** if present (e.g., "CO-197", "PR-1"). Recognize the adjustment group prefix (`CO`, `PR`, `OA`, `PI`).
   - **Dates** mentioned in the question or context.
   - **Member-relationship references** (e.g., "my husband", "my daughter") — capture but flag as not requiring eligibility lookup (eligibility is out of scope for this pipeline).
   - **Cost-share terms** (copay, coinsurance, deductible, OOP max).
3. Write a one-line restatement: "What the rep wants to know:" — a normalized version of the question without filler words.
4. Decide `needs_clarification`:
   - If the question clearly belongs to one of the three covered intents AND the entities needed to answer it are present (or are general enough that they don't need to be entity-specific), set `needs_clarification: false`.
   - If the question clearly belongs to one of the three covered intents BUT specific entities are missing (e.g., "I got a bill for my MRI" — claims-flavored, but no denial code), set `needs_clarification: true` and populate `missing_entities` with what's needed.
   - **Do not** set `needs_clarification: true` when the question is *outside* the covered intents — that's an `out_of_scope` case to be handled at `02_classify`, not here.

## Outputs

Write `runs/<run_id>/01_intake.md` with the following structure:

```markdown
# 01_intake — <run_id>

## Cleaned question
<the verbatim member question, lightly cleaned for typos/punctuation>

## Context (if provided)
<rep's optional context blockquote, or "none">

## Entities
- drug: <name | none>
- service: <name | none>
- cpt_hcpcs: <code | none>
- denial_code: <CO-XXX | PR-X | OA-XX | none>
- dates: <list | none>
- member_relationship: <e.g., "husband (covered dependent — no eligibility check needed)" | none>
- cost_share_terms_mentioned: <list | none>

## What the rep wants to know
<one-line restatement>

## Needs clarification
needs_clarification: <true | false>
missing_entities: [<list>] | none
```

This file is the canonical I/O contract for downstream stages. Stages that read `01_intake.md` cite the file path only; they do not restate this schema.

## Failure modes

- **Empty or unreadable `00_question.md`** → write a stub `01_intake.md` with `error: empty_input` and stop. No downstream stages run.
- **Non-English question** → same as empty input; flag for human review.
- `needs_clarification: true` is **not** a failure mode — it's a normal positive output that downstream stages handle.

## Invocation (Claude Code — paste into prompt)

```
Read 01_intake/contract.md and follow it. Inputs:
- runs/<run_id>/00_question.md
- shared/glossary.md

Produce runs/<run_id>/01_intake.md per the Outputs schema in the contract.
```
