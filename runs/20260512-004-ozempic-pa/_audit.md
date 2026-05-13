# Stage audit — 20260512-004-ozempic-pa

## 01_intake
Files read:
- 01_intake/contract.md
- runs/20260512-004-ozempic-pa/00_question.md
- shared/glossary.md
Output: runs/20260512-004-ozempic-pa/01_intake.md

## 02_classify
Files read:
- 02_classify/contract.md
- runs/20260512-004-ozempic-pa/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md
Output: runs/20260512-004-ozempic-pa/02_classify.md

## 03_route
Files read:
- 03_route/contract.md
- runs/20260512-004-ozempic-pa/02_classify.md
- shared/rep_persona.md
- reference/acme_kb/_index.md
Output: runs/20260512-004-ozempic-pa/03_route.md

## 04_extract
Files read:
- 04_extract/contract.md
- runs/20260512-004-ozempic-pa/03_route.md
- reference/acme_kb/_index.md
- reference/acme_kb/prior_auth/pa_index.md
- reference/acme_kb/prior_auth/policies/ozempic.md
Output: runs/20260512-004-ozempic-pa/04_extract.md

## 05_compose
Files read:
- 05_compose/contract.md
- runs/20260512-004-ozempic-pa/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md
Output: runs/20260512-004-ozempic-pa/05_compose-answer.md
