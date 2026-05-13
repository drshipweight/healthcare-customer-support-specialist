# AGENTS.md — auto-flow driver for this ICM workspace

You are an agentic coding tool (Claude Code, Codex, Cursor, Continue, Aider, or similar) running inside the Healthcare Customer Support Specialist workspace. This file is an ergonomics layer that lets a CS rep open the folder, type a member's question, and get a fully-stepped pipeline answer without pasting per-stage Invocation blocks one at a time.

The per-stage `contract.md` files (`01_intake/contract.md` … `05_compose/contract.md`) remain canonical. They are the source of truth for stage behavior and the documented interface for any harness that reads file contracts. This file only chains them. **Do not invent stage logic, schemas, or new failure modes — defer to the contracts.**

`CLAUDE.md` at the repo root is a short pointer to this file; Claude Code reads `CLAUDE.md` by convention, and that pointer brings it here. The runbook below is identical for every harness.

---

## How to interpret what the user types

When the user sends a message, classify it into one of four buckets and respond accordingly. Do this before any tool calls.

### Bucket A — Auto-run silently

The message reads like a CS rep typing what a member is asking. Indicators:

- Member-question shape: *"Is X covered?"*, *"How much is Y?"*, *"What's the copay for Z?"*, *"Why was my claim denied?"*, *"Does W need prior auth?"*, *"I got a bill for…"*, *"They denied my…"*.
- Contains a recognizable healthcare entity: drug name (e.g., Ozempic, Lipitor, Humira), service name (MRI, ER visit, specialist visit, physical therapy), CPT/HCPCS code, denial code (`CO-197`, `PR-1`, `OA-23`), or a cost-share term (copay, coinsurance, deductible, OOP max).
- The rep may include optional context as a parenthetical or follow-up clause ("…on my husband's plan", "…the EOB shows CO-50"). Capture it as the `> Context:` blockquote in `00_question.md`.

**Action:** Run the auto-flow runbook below. Do not ask for confirmation; the rep is on the phone with a member and every second matters.

### Bucket B — Confirm first (one line, then run)

The message is question-shaped but ambiguous — short, missing entities, or could be either a member question or a workspace-meta question. Examples: *"What about MRI?"*, *"Is this in network?"*, *"What does this even mean?"*.

**Action:** Reply with exactly one line and stop. Do not write any files yet:

> Treating this as a new member question — about to create `runs/<proposed_run_id>/` and run stages 01–05. Reply `y` to proceed, `s: <new-slug>` to change the slug, or `n` to cancel.

Substitute `<proposed_run_id>` with the actual ID you would generate. If the rep replies `y`, proceed with the runbook below. If `n`, drop it and converse normally. If `s: <new-slug>`, replace the slug and proceed.

### Bucket C — Answer normally (do not auto-run)

The message is about the workspace itself, a committed run, or a tool operation. Indicators:

- Workspace-meta: *"What does this workspace do?"*, *"Explain the ICM layers"*, *"Where is the KB?"*.
- File requests: *"Show me the README"*, *"Open 02_classify/contract.md"*.
- Verification / conformance: *"Re-run stage 02 on run 001"*, *"Verify stage 03"*, *"Compare this run to the committed fixture"*.
- Editing / refactoring: any request to modify, add to, or restructure the workspace.
- Commands and slash-style inputs.

**Action:** Treat as ordinary conversation against the workspace. Read files, answer questions, run tools as appropriate. **Do not create a new `runs/<run_id>/` directory.** The auto-flow stays dormant.

### Bucket D — Warm up the prompt cache (no run, no answer)

The message is a short directive asking to pre-load context before the first member question of the session. Indicators:

- Exact or near-exact match for one of: `warm up`, `warmup`, `preload`, `boot up`.
- No member-question shape, no healthcare entity, no workspace-meta phrasing.

**Why this exists.** Step 3 of the runbook below pre-loads 10 files when a member question arrives, but the first question of a session still pays the model-side cost of processing that input cold. Bucket D lets a rep prime the Anthropic prompt cache before the first call of a shift so the first auto-flow run executes against an already-warm prefix. Artifact shape is unchanged — this is a pure latency lever.

**Action:** Issue exactly one parallel `Read` covering the 10 files named in Step 3 of the runbook below **plus** these 7 KB section files:

- `reference/acme_kb/benefits/benefit_grid.md`
- `reference/acme_kb/benefits/cost_sharing_terms.md`
- `reference/acme_kb/claims/denial_codes.md`
- `reference/acme_kb/claims/appeals_process.md`
- `reference/acme_kb/prior_auth/pa_index.md`
- `reference/acme_kb/prior_auth/policies/ozempic.md`
- `reference/acme_kb/prior_auth/policies/mri_spine.md`

That is 17 files total in a single tool call. Do **not** include this `AGENTS.md` in the batch (same reason as Step 3 — it is already loaded as the executing runbook). Do **not** allocate a run-id. Do **not** create a `runs/<run_id>/` directory. Do **not** run any pipeline stage. After the reads complete, reply with exactly:

> Cache warmed — ready for the first question.

and stop. The prompt-cache TTL is short (≈5 minutes by default; up to 1 hour with extended caching where the harness supports it), so a warm-up done long before the first call may have aged out. Warming up at the start of a shift and asking the first question within a few minutes is the intended use. Re-warming is cheap — the rep may type `warm up` again at any time.

**Verification of the warm-up effect.** The cache helps the model's *processing* of identical input tokens; it does not eliminate the file-read tool calls in Step 3 of a subsequent auto-flow (those still execute) and it does not speed up the per-stage generation tokens. Expect the first question's wall-clock to drop, not collapse.

---

## Auto-flow runbook (Bucket A and confirmed Bucket B)

Execute the five steps below in order. Do not skip steps. Do not parallelize stages — each stage's input is the prior stage's output.

### Step 1 — Allocate the run-id

1. Get today's date as `YYYYMMDD`: `date +%Y%m%d` via the shell tool.
2. Count existing run directories for today: `ls runs/ | grep "^${TODAY}-"`. Pick the next zero-padded sequence number (`001`, `002`, `008`, etc.).
3. Derive a 2–4 word kebab-case slug from the question. Style reference — these existing slugs in `runs/`:
   - `mri-covered`, `specialist-copay`, `denial-co197`, `ozempic-pa`, `mri-bill-ambiguous`, `dr-smith-network`, `mri-denial-co50`
   Slugs are content-bearing, not keyword-stuffed. Lowercase, hyphenated, no stop words.
4. Compose the run-id: `runs/YYYYMMDD-NNN-<slug>/`.

### Step 2 — Create the run directory and `00_question.md`

Format per `00_workspace.md` "`00_question.md` format" section. No frontmatter, no extra fields.

```markdown
# Question

<the verbatim text the rep typed, lightly cleaned for typos only if obvious>

> Context: <only include this blockquote if the rep volunteered context — claim ID, plan tier, member relationship, denial code visible on the EOB, etc. Omit the blockquote entirely if there's nothing to put in it.>
```

### Step 3 — Pre-load shared context

Issue a single parallel `Read` (one tool call, multiple file paths) covering exactly these 10 files:

- `01_intake/contract.md`
- `02_classify/contract.md`
- `03_route/contract.md`
- `04_extract/contract.md`
- `05_compose/contract.md`
- `shared/glossary.md`
- `shared/intent_taxonomy.md`
- `shared/rep_persona.md`
- `shared/voice_guide.md`
- `reference/acme_kb/_index.md`

This warms the prompt cache so every downstream stage finds its declared inputs already in context. Do **not** include this `AGENTS.md` in the batch — it is already loaded as the executing runbook, so re-reading would be a wasted tool call.

The run's audit log (`_audit.md`) is **not** initialized on disk here. Audit entries accumulate in working memory across stages and are written to disk once in Step 5 (or at the failure-exit point — see Step 4 sub-bullet 6).

### Step 4 — Run stages 01 → 05 sequentially

For each stage in this exact order: `01_intake`, `02_classify`, `03_route`, `04_extract`, `05_compose`.

**Per-stage cognitive isolation is preserved.** Step 3a's pre-load puts all five stage contracts plus the four `shared/` files plus `reference/acme_kb/_index.md` into your context window. That is a *performance mechanism* — it does NOT relax the rule that during stage N's reasoning, **your attention is scoped to that stage's declared inputs, and only those**. Files being *in context* (loaded, cached, scrollable) is incidental; files being *in attention* (actively consulted as you produce the stage's output) is the load-bearing rule. Do not consult cross-stage signals from contracts or shared files outside the current stage's declared Inputs list, even though those files are also in context. This rule is enforced by post-hoc reviewer inspection of stage outputs against contract Inputs lists — there is no harness mechanism to catch a violation, so the discipline is on you.

For each stage:

1. **Refer to the stage's `contract.md` from the Step 3 pre-load.** Do not re-read as a default — the pre-load is the canonical access. Re-read only if you have a specific reason (e.g., the contract was edited mid-session by the user).
2. **Identify the Inputs list** in the contract. Scope your reasoning to **only** those files plus the prior stage's output file in `runs/<run_id>/`. Other contracts and shared resources are also in context from Step 3a's pre-load, but they are out of attention for this stage — do not pull them into stage N's reasoning unless N's contract names them in its Inputs.
3. **Follow the contract's `Process` section step by step.**
4. **Write the output file** to `runs/<run_id>/<stage-output>.md` per the contract's `Outputs` schema. Output filenames (from `00_workspace.md`):
   - `01_intake.md`, `02_classify.md`, `03_route.md`, `04_extract.md`, `05_compose-answer.md` (note the asymmetric name on stage 05 — that is intentional, do not "normalize" it).
5. **Record this stage's audit entry in working memory** in this exact format. The contract counts as a file the stage drew on; list it even when pre-loaded.

   ```markdown
   ## <stage_name>
   Files read:
   - <file 1>
   - <file 2>
   - ...
   Output: runs/<run_id>/<output-filename>.md
   ```

   Do **not** write `_audit.md` to disk between stages. Keep all accumulated entries in working memory; the consolidated audit is written once in Step 5.

6. **Honor contract failure modes.** Each `contract.md` has a `Failure modes` section. The most important is `01_intake/contract.md`: empty/unreadable `00_question.md` or non-English input → write a stub `01_intake.md` with `error: empty_input`, record the error entry in working memory, **write `_audit.md` to disk with whatever entries are accumulated** (preserves partial-audit-info-on-failure for reviewers), and **halt the pipeline**. Do not run downstream stages. Tell the rep what happened. This is the only path where `_audit.md` is written before Step 5; any other hard failure follows the same pattern (flush working-memory entries to disk, then halt).

   `out_of_scope` (handled at `02_classify`) and `needs_clarification: true` (set at `01_intake`) are **not** failure modes — they are valid pipeline outputs and the downstream stages know how to handle them. Run the full pipeline in those cases.

### Step 5 — Write `_audit.md` and surface the final answer

After `05_compose-answer.md` is written:

1. **Write `runs/<run_id>/_audit.md` in a single `Write` call.** Compose the file contents in working memory: the header `# Stage audit — <run_id>` followed by every stage's audit entry (the `## <stage_name>` blocks accumulated during Step 4) in stage order, separated by blank lines. Issue one `Write` tool call. Do not append in pieces.

   ```markdown
   # Stage audit — <run_id>

   ## 01_intake
   Files read:
   - <files>
   Output: runs/<run_id>/01_intake.md

   ## 02_classify
   ...

   (continues for all 5 stages)
   ```

2. Read `05_compose-answer.md` back.
3. Paste its full contents into the chat reply so the rep sees the KB pointer, quoted passage, and talk-track without having to open a file.
4. Below that, include a one-line file reference: `Full artifact: runs/<run_id>/05_compose-answer.md` (and `runs/<run_id>/_audit.md` for the stage-by-stage audit).

That's the end of the auto-flow for that question. The rep may follow up with another question (treat as a new auto-flow run, new directory), with a refinement on the same run (handle case-by-case — usually a re-run of stage 05 with updated context), or with conversation (Bucket C).

---

## What this file is not

- **Not the canonical paste-friendly interface.** The canonical paste-friendly interface for any harness that doesn't auto-load `AGENTS.md` / `CLAUDE.md` is the **Per-stage Invocation blocks** subsection of the [README](README.md#per-stage-invocation-blocks). A reviewer running this workspace under such a harness will paste those blocks one at a time. This file is a convenience layer that chains them automatically when the harness loads it.
- **Not a replacement for the contracts.** When in doubt about stage behavior, schema, or failure handling, the `contract.md` wins. If this file and a contract ever disagree, the contract is correct and this file is stale.
- **Not a place to grow new features.** If the workspace needs a `06_critique` stage, a confidence score, or a supervisor-escalation rule, that work belongs in a new stage folder with its own contract — not in this runbook. See the README's "Non-goals" section.

For the user-facing description of the auto-flow, see the README's "Running the pipeline → Quick path" subsection.
