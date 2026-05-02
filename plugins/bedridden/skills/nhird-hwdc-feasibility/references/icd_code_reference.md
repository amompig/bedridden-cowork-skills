# ICD-10-CM and procedure code reference for ED-ultrasound cohorts

## Trauma (FAST / eFAST indication)
- Blunt abdominal trauma: S30–S39 (abdomen / lower back / pelvis)
- Hemoperitoneum: K66.1
- Splenic injury: S36.0
- Hepatic injury: S36.1
- Renal injury: S37.0
- Traumatic pneumothorax: S27.0
- Polytrauma: T07
- Procedure: trauma resuscitation, surgical exploration codes (laparotomy, splenectomy, hepatic resection)
- Severity proxies: ICU admission flags, ventilator days, transfusion claims, blood-product use

## Cardiac POCUS / dyspnea
- ADHF: I50.21 / I50.23 / I50.43 (acute on chronic; HFrEF / HFpEF subdivision)
- Acute respiratory failure: J96.0x / J96.2x
- Pulmonary edema: J81.0
- Dyspnea (chief complaint): R06.0x
- Chest pain: R07.x
- ACS: I20–I22
- Cardiac tamponade: I31.4

## Lung POCUS
- Pneumonia: J18.x
- COPD exacerbation: J44.1
- Pleural effusion: J90, J91
- ARDS: J80

## Shock differentiation (RUSH)
- Cardiogenic shock: R57.0
- Hypovolemic shock: R57.1
- Septic shock: R65.21
- Other / unspecified shock: R57.8 / R57.9

## ED encounter identification (Taiwan-specific)
- 健保門急診醫令檔 visit type code for ED
- Outpatient procedure codes for CXR (76.x) and formal echo (89.x)
- Triage acuity (檢傷分類): not directly extractable; proxy via vital sign claims or ICU admission

## Linkable databases
- 死亡登記檔 (Death Registry) — for mortality outcomes; cause-of-death detail requires separate application
- 癌症登記檔 (Cancer Registry) — for oncology imaging research
- 重大傷病檔 (Catastrophic Illness Registry) — proxy for severity
- 出生通報檔 / 出生登記檔 — for perinatal research
- 全民健保藥品查詢系統 — drug-level granularity

## Known coding caveats
- ICD-10-CM granularity varies by hospital coding habits — sensitivity analysis required for any cohort definition
- POCUS has **no NHI reimbursement code** (see `caveats_and_constraints.md` for workarounds)
- Codes evolve. When uncertain about current ICD-10-CM versions, verify via 衛福部 official ICD reference.
