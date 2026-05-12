# Stage audit — 20260512-010-dr-smith-network

## 01_intake
Files read:
- runs/20260512-010-dr-smith-network/00_question.md
- shared/glossary.md
Output: runs/20260512-010-dr-smith-network/01_intake.md
Start: 1778625604
End: 1778625620
Duration: 16s

## 02_classify
Files read:
- runs/20260512-010-dr-smith-network/01_intake.md
- shared/intent_taxonomy.md
- shared/rep_persona.md
Output: runs/20260512-010-dr-smith-network/02_classify.md
Start: 1778625625
End: 1778625637
Duration: 12s

## 03_route
Files read:
- runs/20260512-010-dr-smith-network/02_classify.md
- runs/20260512-010-dr-smith-network/01_intake.md
- shared/rep_persona.md
- reference/acme_kb/_index.md
Output: runs/20260512-010-dr-smith-network/03_route.md
Start: 1778625642
End: 1778625652
Duration: 10s

## 04_extract
Files read:
- runs/20260512-010-dr-smith-network/03_route.md
- reference/acme_kb/_index.md
Output: runs/20260512-010-dr-smith-network/04_extract.md
Start: 1778625657
End: 1778625662
Duration: 5s

## 05_compose
Files read:
- runs/20260512-010-dr-smith-network/04_extract.md
- shared/rep_persona.md
- shared/voice_guide.md
Output: runs/20260512-010-dr-smith-network/05_compose-answer.md
Start: 1778625667
End: 1778625677
Duration: 10s

## Total

Start: 1778625595
End: 1778625682
Duration: 87s
