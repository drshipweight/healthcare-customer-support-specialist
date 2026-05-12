# `05_compose` — Contract

## Purpose

Produce the final rep-facing answer: `Where to look` (KB pointer with resolved file path), `What it says` (verbatim KB quote), and `Suggested phrasing` (draft talk-track the rep adapts before speaking to the member).

Three distinct output branches, picked deterministically from the upstream state:

1. **Normal branch** — `04_extract` has extracted passages. Produce all three sections, with the talk-track subject to `voice_guide.md`'s three substantive guards.
2. **Out-of-scope branch** — `02_classify` set `primary_intent: out_of_scope` (`04_extract` has empty extract, `empty_reason: out_of_scope`). Produce only `Suggested phrasing` — a warm-transfer talk-track.
3. **Needs-clarification branch** — either `needs_clarification: true` was passed through from `01_intake`, OR `04_extract` has empty extract with `empty_reason: no_kb_match`. Produce only `Suggested phrasing` — a clarification talk-track that names the specific information the rep should ask the member for.

This is the only stage where paraphrase is permitted, and only in the `Suggested phrasing` section.

## Inputs

- `runs/<run_id>/04_extract.md` — schema canonical in `04_extract/contract.md`. Contains the quoted passages (or empty extract).
- The full pass-through chain (via `04_extract.md`): `needs_clarification`, `missing_entities`, `primary_intent`.
- `shared/rep_persona.md` — audience context for the talk-track register.
- `shared/voice_guide.md` — tone constraints AND the three substantive guards (preserve conditional clauses, name network qualifier, name criteria gate).

## Process

1. Read `04_extract.md`. Decide which branch applies:
   - `extracted passages` present → **Normal branch**.
   - `empty_reason: out_of_scope` → **Out-of-scope branch**.
   - `empty_reason: no_kb_match` OR `needs_clarification: true` → **Needs-clarification branch**.
2. Read `shared/voice_guide.md` and `shared/rep_persona.md`.
3. Compose the output for the relevant branch (see Outputs).
4. For the Normal branch, before finalizing the talk-track, verify it satisfies the three substantive guards:
   - Guard 1: Are all conditional clauses from the quoted passage preserved? (e.g., "after deductible", "after step therapy")
   - Guard 2: When the quoted passage has both in-network and out-of-network values and the member's network is unknown, does the talk-track name the network qualifier and offer to look up the other?
   - Guard 3: For PA-related answers, does the talk-track surface the criteria the prescriber will need to document?

   If any guard fails, revise the talk-track before writing the output file.

## Outputs

Write `runs/<run_id>/05_compose-answer.md` with the structure for the applicable branch. **Emit only the chosen branch's headers — never two, never all three.** Pick branch based on the upstream signals enumerated in the Process section above:

- `extracted passages` present in `04_extract.md` → **Normal branch**.
- `empty_reason: out_of_scope` in `04_extract.md` → **Out-of-scope branch**.
- `empty_reason: no_kb_match` OR `needs_clarification: true` from `04_extract.md`'s passed-through fields → **Needs-clarification branch**.

### Normal branch

```markdown
# 05_compose — <run_id>

## Where to look
- `<SECTION_ID>` — <resolved/path.md>
- (additional pointers / cross-references as applicable, in display order: primary first, secondary second, cross-references after)

## What it says
> <verbatim KB quote from 04_extract.md>

> <additional quoted passages if multiple pointers>

## Suggested phrasing
<draft talk-track, ≤ 4 sentences, per voice_guide.md>

<if cross-references present:>
**You may also want to check:** <natural-language summary of cross-referenced sections, with their section IDs cited inline>
```

### Out-of-scope branch

```markdown
# 05_compose — <run_id>

## Where to look
(none — question is outside the categories this demo covers: <category name from route's rationale>)

## Suggested phrasing
<warm-transfer talk-track, ≤ 4 sentences, per voice_guide.md>
```

### Needs-clarification branch

```markdown
# 05_compose — <run_id>

## Where to look
(none yet — clarification needed from the member)

## What's missing
<list, drawn from intake's missing_entities or route's empty rationale>

## Suggested phrasing
<clarification talk-track, ≤ 4 sentences, phrased as a question the rep asks the member, per voice_guide.md>
```

## Failure modes

- **Upstream error** from any prior stage → write `error: upstream_failure` with the upstream stage's error code and stop. No talk-track is produced for upstream failures (different from out-of-scope or needs-clarification, which ARE valid downstream outputs).
- **Talk-track fails a substantive guard** during self-check (step 4 above) → revise and rewrite before producing the output. Do not ship a guard-failing talk-track.
