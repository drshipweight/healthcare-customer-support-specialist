# Stage audit — 20260512-011-mri-covered

## 01_intake
Files read:
- 01_intake/contract.md
- runs/20260512-011-mri-covered/00_question.md
- shared/glossary.md
Output: runs/20260512-011-mri-covered/01_intake.md
Start: 1778626524
End: 1778626535
Duration: 11s

## 02_classify
Files read:
- 02_classify/contract.md
- runs/20260512-011-mri-covered/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md
Output: runs/20260512-011-mri-covered/02_classify.md
Start: 1778626541
End: 1778626552
Duration: 11s

## 03_route
Files read:
- 03_route/contract.md
- runs/20260512-011-mri-covered/02_classify.md
- shared/rep_persona.md
- reference/acme_kb/_index.md
Output: runs/20260512-011-mri-covered/03_route.md
Start: 1778626560
End: 1778626572
Duration: 12s

## 04_extract
Files read:
- 04_extract/contract.md
- runs/20260512-011-mri-covered/03_route.md
- reference/acme_kb/_index.md
- reference/acme_kb/benefits/benefit_grid.md
Output: runs/20260512-011-mri-covered/04_extract.md
Start: 1778626580
End: 1778626592
Duration: 12s

## 05_compose
Files read:
- 05_compose/contract.md
- runs/20260512-011-mri-covered/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md
Output: runs/20260512-011-mri-covered/05_compose-answer.md
Start: 1778626601
End: 1778626616
Duration: 15s

## Total

Start: 1778626488
End: 1778626616
Duration: 128s
