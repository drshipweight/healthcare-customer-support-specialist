# `04_extract` — Contract

## Purpose

Resolve each section ID emitted by `03_route` to a current file path (via `_index.md`), open the file, and quote the relevant passage **verbatim**. When a denial-code row has a populated `cross_references` column, also pull and quote the cross-referenced passages so `05_compose` can surface them in a "you may also want to check..." callout.

Verbatim quoting is the single most important rule of this stage. The talk-track produced later is the *only* place where paraphrase is permitted.

## Inputs

- `runs/<run_id>/03_route.md` — schema canonical in `03_route/contract.md`. Contains pointers as section IDs and (in empty cases) `empty_reason`.
- `reference/acme_kb/_index.md` — used to resolve section IDs to current file paths.
- The specific KB files that the resolved paths point to. Open only those files; do not load the whole KB.

## Process

KB file reads are issued in **two parallel waves** rather than sequentially. `_index.md` is already loaded from the run-start pre-load, so all section-ID resolution happens in working memory before any KB file is opened.

1. Read `03_route.md`. If `pointers` is empty, write the empty-extract output (see below) and stop — no KB files to open.
2. **Wave 1 — primary + secondary pointer reads.** Collect every pointer's section ID from `03_route.md`. Resolve each via `_index.md` (already in context) to a file path. Deduplicate so each file is read once even when primary and secondary point at the same file. Issue **one parallel `Read` batch** covering every wave-1 KB file. Find the section keyed to each pointer's ID and quote the relevant passage **verbatim** — do not summarize, paraphrase, or trim conditions. Quote enough surrounding context that a reader of `04_extract.md` alone could verify the answer.
3. **Cross-reference discovery.** Among the wave-1 results, find any denial-code rows (pointers shaped `CLM-1.<code>`) whose `cross_references` column is populated. Collect every cross-referenced section ID across all such rows. Resolve each via `_index.md`. Deduplicate against the wave-1 file set so you don't re-read a file that's already in working memory.
4. **Wave 2 — cross-reference reads.** If wave-1 surfaced any cross-references to files not already read, issue **one parallel `Read` batch** covering those files. Quote each cross-referenced passage verbatim. If wave-1 surfaced no cross-references (or all cross-referenced files were already in the wave-1 batch), skip this wave.
5. Mark cross-reference passages as such in the output (see `## Extracted passages` template's `### Cross-references` subsection).
6. Pass through `needs_clarification` and `missing_entities` from upstream.

The two-wave structure exists because cross-references are discovered *inside* wave-1 results — they cannot be batched with the primary reads. For a question with no cross-references (typical benefits lookup), wave 2 is empty and the stage issues exactly one parallel `Read` batch. For a question with cross-references (e.g., a CO-50 denial that points at the appeals process), wave 1 reads the primary file(s) and wave 2 reads the cross-referenced file(s).

## Outputs

Write `runs/<run_id>/04_extract.md` with the structure for the applicable branch. **Emit only the chosen branch's headers — never both.** Pick branch based on upstream signal from `03_route.md`:

- `pointers: [<one or more>]` from route → use the **Extracted passages** branch below.
- `pointers: []` from route → use the **Empty extract** branch below.

In both branches, the `## Passed through` footer is always included.

### Extracted passages branch (when route returned pointers)

```markdown
# 04_extract — <run_id>

## Extracted passages

### Primary pointer: `<SECTION_ID>` (file: `<resolved/path.md>`)
> <verbatim quoted passage from the KB file>

### Secondary pointer (if present): `<SECTION_ID>` (file: `<resolved/path.md>`)
> <verbatim quoted passage>

### Cross-references for `<SECTION_ID>` (if applicable)
- `<XREF_SECTION_ID>` (file: `<resolved/path.md>`)
  > <verbatim quoted passage>
- `<XREF_SECTION_ID>` (file: `<resolved/path.md>`)
  > <verbatim quoted passage>

## Passed through
needs_clarification: <true | false>
missing_entities: [<list>] | none
```

### Empty extract branch (when route returned `pointers: []`)

```markdown
# 04_extract — <run_id>

## Empty extract
empty_reason: <out_of_scope | no_kb_match>
rationale_from_route: <copy from 03_route>

## Passed through
needs_clarification: <true | false>
missing_entities: [<list>] | none
```

Quoted passages use `>` blockquote syntax. Include enough text that a reader can verify the answer without re-opening the KB file.

## Failure modes

- **`pointers: []` from route** → write empty extract with `empty_reason` and `rationale_from_route` populated. Pass through to compose. This is not an error — it's the route's designed output for out-of-scope or no-KB-match cases.
- **Section ID doesn't resolve via `_index.md`** → log the broken pointer in the output and continue with the remaining pointers. If no pointers resolve, write empty extract with `empty_reason: resolution_failure`. This signals KB drift (the `_index.md` is out of sync with what `03_route` knows) and should be fixed at the source.
- **Resolved KB file doesn't contain the section ID** → same as above; log and continue.
