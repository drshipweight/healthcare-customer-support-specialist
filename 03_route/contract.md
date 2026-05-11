# `03_route` — Contract

## Purpose

Given the classified intent and the entities from intake, identify the specific KB section IDs that answer the member's question. Emit **section IDs only** (no file paths). Path resolution happens later, in `04_extract`, via `reference/acme_kb/_index.md`.

Three distinct output shapes:
1. **Normal**: one or more `pointers`, each a section ID with a short rationale.
2. **Out-of-scope**: `pointers: []`. Rationale names that the question is outside configured categories.
3. **No-KB-match within a valid category**: `pointers: []`. Rationale names which subtree was searched and what didn't match. (Different from out-of-scope — different downstream language.)

## Inputs

- `runs/<run_id>/02_classify.md` — schema canonical in `02_classify/contract.md`.
- `shared/rep_persona.md` — informs which pointers are most actionable for the rep.
- `reference/acme_kb/_index.md` — the catalog of every KB section ID and its title. NOT the full KB content — just the index.

## Process

1. Read `02_classify.md`. Note `primary_intent`, optional `secondary_intent`, `needs_clarification`, and the rationale.
2. Read `01_intake.md` indirectly via `02_classify`'s passed-through entities (or re-load `01_intake.md` if needed for entity detail).
3. Read `_index.md`. Note the section IDs in the subtree(s) corresponding to the classified intent(s).
4. Decide pointer shape:
   - **`primary_intent: out_of_scope`** → emit `pointers: []` with rationale naming the actual category (eligibility, billing, network, pharmacy) and suggesting where to transfer.
   - **`primary_intent` valid AND entities match** → emit one or more `pointers`. Each pointer is `{section_id, rationale}`. For the cross-cutting `CO-197` case, emit `CLM-1.CO-197` as the primary pointer; the `cross_references` listed in that KB row will be pulled by `04_extract` automatically.
   - **`primary_intent` valid BUT no KB section matches the entities** (e.g., denial code not in the demo table) → emit `pointers: []` with rationale naming what subtree was searched (e.g., "searched `CLM-1.*` for denial code XX-99; not present in the demo subset"). This is distinct from `out_of_scope`.
   - **`secondary_intent` is set** → optionally emit one additional pointer from the secondary intent's subtree, marked as secondary. Only do this when the secondary intent has a concrete entity match; do not add a generic secondary pointer.
   - **`needs_clarification: true` from intake** → emit best-guess pointers for the primary intent if you can (so the talk-track can name the right shelf), but downstream stages will short-circuit at compose. If no entities are present to anchor any pointer, emit `pointers: []`.

## Outputs

Write `runs/<run_id>/03_route.md` with the following structure:

```markdown
# 03_route — <run_id>

## Pointers
<one of the following>

### Normal — pointers present
- `<SECTION_ID>` (primary) — <rationale, 1 sentence>
- `<SECTION_ID>` (secondary, optional) — <rationale>

### Empty — out_of_scope
pointers: []
empty_reason: out_of_scope
rationale: <the actual category the question belongs to + transfer suggestion>

### Empty — no KB match within valid category
pointers: []
empty_reason: no_kb_match
rationale: <subtree searched + what specifically didn't match>

## Passed through
needs_clarification: <true | false>
missing_entities: [<list>] | none
```

Pick exactly one of the three shapes. The producing schema for `04_extract` to consume.

## Failure modes

- **Upstream error** from `02_classify` → write `error: upstream_empty` and stop.
- **`_index.md` missing or unreadable** → write `error: index_unavailable` and stop. This is a deployment failure, not a content failure.

## Invocation (Claude Code — paste into prompt)

```
Read 03_route/contract.md and follow it. Inputs:
- runs/<run_id>/02_classify.md
- runs/<run_id>/01_intake.md
- shared/rep_persona.md
- reference/acme_kb/_index.md

Produce runs/<run_id>/03_route.md per the Outputs schema in the contract.
```
