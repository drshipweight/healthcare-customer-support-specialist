# Stage audit — 20260512-011-mri-co50-coverage

## 01_intake
Files read:
- 01_intake/contract.md
- runs/20260512-011-mri-co50-coverage/00_question.md
- shared/glossary.md
Output: runs/20260512-011-mri-co50-coverage/01_intake.md
Start: 1778626516
End: 1778626529
Duration: 13s

## 02_classify
Files read:
- 02_classify/contract.md
- runs/20260512-011-mri-co50-coverage/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md
Output: runs/20260512-011-mri-co50-coverage/02_classify.md
Start: 1778626536
End: 1778626548
Duration: 12s

## 03_route
Files read:
- 03_route/contract.md
- runs/20260512-011-mri-co50-coverage/02_classify.md
- runs/20260512-011-mri-co50-coverage/01_intake.md
- shared/rep_persona.md
- reference/acme_kb/_index.md
Output: runs/20260512-011-mri-co50-coverage/03_route.md
Start: 1778626555
End: 1778626566
Duration: 11s

## 04_extract
Files read:
- 04_extract/contract.md
- runs/20260512-011-mri-co50-coverage/03_route.md
- reference/acme_kb/_index.md
- reference/acme_kb/claims/denial_codes.md
- reference/acme_kb/benefits/benefit_grid.md
- reference/acme_kb/claims/appeals_process.md
Output: runs/20260512-011-mri-co50-coverage/04_extract.md
Start: 1778626574
End: 1778626600
Duration: 26s

## 05_compose
Files read:
- 05_compose/contract.md
- runs/20260512-011-mri-co50-coverage/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md
Output: runs/20260512-011-mri-co50-coverage/05_compose-answer.md
Start: 1778626608
End: 1778626635
Duration: 27s

## Total

Start: 1778626486
End: 1778626635
Duration: 149s
