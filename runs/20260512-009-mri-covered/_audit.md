# Stage audit — 20260512-009-mri-covered

## 01_intake
Files read:
- runs/20260512-009-mri-covered/00_question.md
- shared/glossary.md
- 01_intake/contract.md
Output: runs/20260512-009-mri-covered/01_intake.md
Start: 1778625441
End: 1778625456
Duration: 15s

## 02_classify
Files read:
- runs/20260512-009-mri-covered/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md
- 02_classify/contract.md
Output: runs/20260512-009-mri-covered/02_classify.md
Start: 1778625461
End: 1778625470
Duration: 9s

## 03_route
Files read:
- runs/20260512-009-mri-covered/02_classify.md
- runs/20260512-009-mri-covered/01_intake.md
- shared/rep_persona.md
- reference/acme_kb/_index.md
- 03_route/contract.md
Output: runs/20260512-009-mri-covered/03_route.md
Start: 1778625482
End: 1778625490
Duration: 8s

## 04_extract
Files read:
- runs/20260512-009-mri-covered/03_route.md
- reference/acme_kb/_index.md
- reference/acme_kb/benefits/benefit_grid.md
- 04_extract/contract.md
Output: runs/20260512-009-mri-covered/04_extract.md
Start: 1778625496
End: 1778625506
Duration: 10s

## 05_compose
Files read:
- runs/20260512-009-mri-covered/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md
- 05_compose/contract.md
Output: runs/20260512-009-mri-covered/05_compose-answer.md
Start: 1778625512
End: 1778625528
Duration: 16s

## Total

Start: 1778625435
End: 1778625529
Duration: 94s
