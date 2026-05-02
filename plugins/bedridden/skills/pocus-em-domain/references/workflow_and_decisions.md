# ED workflow bottlenecks and downstream decisions

## Key workflow bottlenecks (potential research targets)

- **Door-to-scan time**: bedside POCUS (<10 min) vs formal radiology echo (often >60 min, weekday-daytime only)
- **Door-to-decision time** (admit / discharge / OR): commonly the binding KPI
- **ED crowding (擁擠)**: POCUS efficiency gains directly affect throughput
- **Documentation burden**: many POCUS scans not formally archived → invisible in claims and PACS, untrackable for QI or research
- **Training-time conflict**: POCUS skill maintenance competes with other ED duties; skill decay common
- **Equipment availability and rotation**: handheld vs cart-based has different image quality

## Downstream-decision impact mapping

| Clinical scenario | POCUS modality | Decision changed | Downstream measurable outcome |
|---|---|---|---|
| ADHF vs pneumonia (dyspnea) | Lung US + cardiac | Diuretic vs antibiotic | LOS, readmission, mortality |
| Unstable trauma | FAST / eFAST | Direct to OR vs CT | Time-to-OR, mortality |
| Stable trauma | FAST / eFAST | CT first vs observation | CT utilization, missed-injury rate |
| Undifferentiated shock | RUSH | Fluid vs pressors vs intervention | Vasopressor use, mortality |
| Chest pain | Cardiac POCUS | Tamponade / RV strain identification | Time-to-thrombolysis (PE), mortality |
| Acute respiratory failure | Lung US (BLUE) | ADHF / pneumonia / PTX / PE differentiation | Misdiagnosis rate, LOS |
| Pediatric trauma | FAST | Reduce CT exposure | CT rate, missed-injury rate |

## How to pick a binding KPI

For a research topic to be fundable, the downstream outcome must be:
1. **Measurable** — extractable from claims or registry
2. **Clinically meaningful** — clinicians and policy-makers care
3. **Improvable** — changeable by the proposed intervention
4. **Specific enough** — avoids "improves overall ED performance" vague framing

The most defensible binding KPIs for ED POCUS-AI studies:
- Time-to-decision (door-to-OR, door-to-diuretic)
- 30-day mortality / readmission
- Missed-injury / missed-diagnosis rate
- Downstream imaging utilization (CT rate, formal echo rate)
- Cost per encounter

Avoid: "user satisfaction", "scan quality", "image score" — these are not patient-level outcomes and do not survive grant review.
