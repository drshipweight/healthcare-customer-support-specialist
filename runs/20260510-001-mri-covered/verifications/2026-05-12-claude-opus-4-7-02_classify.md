# 02_classify — 20260510-001-mri-covered (re-run 2026-05-12)

## Classification
primary_intent: benefits
secondary_intent: none

## Rationale
"Is my MRI covered?" is a forward-looking coverage question naming a single service (MRI / advanced imaging). The intent taxonomy lists this exact framing as a canonical `benefits` example, and the dominant-label preference rule "what's my copay / is X covered?" without a denial reference applies cleanly. No denial code, claim reference, or PA-criteria framing is present, so `claims` and `prior_auth` do not apply. No second intent is in play — the question has a single clear focus — so `secondary_intent` stays `none`.

## Passed through from intake
needs_clarification: false
missing_entities: none
