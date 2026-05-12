# Stage audit — 20260512-010-mri-co50-coverage

(stage entries appended below as each stage runs)

## 01_intake
Files read:
- runs/20260512-010-mri-co50-coverage/00_question.md
- shared/glossary.md
Output: runs/20260512-010-mri-co50-coverage/01_intake.md
Start: 1778625597
End: 1778625612
Duration: 15s

## 02_classify
Files read:
- runs/20260512-010-mri-co50-coverage/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md
Output: runs/20260512-010-mri-co50-coverage/02_classify.md
Start: 1778625622
End: 1778625641
Duration: 19s

## 03_route
Files read:
- runs/20260512-010-mri-co50-coverage/02_classify.md
- runs/20260512-010-mri-co50-coverage/01_intake.md
- shared/rep_persona.md
- reference/acme_kb/_index.md
Output: runs/20260512-010-mri-co50-coverage/03_route.md
Start: 1778625651
End: 1778625665
Duration: 14s

## 04_extract
Files read:
- runs/20260512-010-mri-co50-coverage/03_route.md
- reference/acme_kb/_index.md
- reference/acme_kb/claims/denial_codes.md
- reference/acme_kb/benefits/benefit_grid.md
- reference/acme_kb/claims/appeals_process.md
Output: runs/20260512-010-mri-co50-coverage/04_extract.md
Start: 1778625672
End: 1778625700
Duration: 28s

## 05_compose
Files read:
- runs/20260512-010-mri-co50-coverage/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md
Output: runs/20260512-010-mri-co50-coverage/05_compose-answer.md
Start: 1778625707
End: 1778625737
Duration: 30s

## Total

Start: 1778625577
End: 1778625737
Duration: 160s
