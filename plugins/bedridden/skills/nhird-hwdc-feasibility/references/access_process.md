# HWDC access process and lead times

## Current nomenclature (2024+)
- "NHIRD via HWDC" or "MOHW integrated data platform"
- HWDC = Health and Welfare Data Science Center under Ministry of Health and Welfare (MOHW)
- Avoid legacy "LHID-only" framing unless citing pre-2016 work

## Access centers (on-site computation)
- 台北 (台大公衛大樓)
- 台中 (中國醫大公衛大樓)
- 高雄 (高雄醫學大學)
- 花蓮 (慈濟大學)

Researchers travel to one of these centers; raw data does not leave.

## Lead time table

| Stage | Typical duration | Notes |
|---|---|---|
| HWDC application (proposal review + fee + account setup) | 3–6 months | Includes scientific review |
| IRB / REC review | 3–6 months | Multi-center adds 1–2 months |
| **Total kickoff to first query** | **6–9 months** | Always flag in feasibility scoring |
| Subsequent queries (after approval) | 1–4 weeks each | With justification memo |

## Computation modality
- **On-site at HWDC center**: standard for outcome linkage analyses
- **Remote computation slots**: limited availability, requires HWDC approval
- **No raw export of patient-level data** under any circumstance

## Multi-center imaging study modality (recommended)

**Federated learning > raw data transfer.** Reasons:
- Avoids 個資法 (Personal Information Protection Act) raw-data-movement friction
- Avoids cross-IRB raw-data sharing approvals
- Compatible with HWDC's on-site computation philosophy
- Preferred by major TW funders post-2022

Existing infrastructure to leverage:
- NCHC (國家高速網路與計算中心) federated health platform
- 工研院 / ITRI health AI federation initiatives
- Hospital-led federated networks (CGMH consortium, NTUH-affiliated)
