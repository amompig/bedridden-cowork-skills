# Audit Checklist — nhird-hwdc-feasibility

Used by **two consumers**:
1. The skill itself, as a final self-gate before delivery.
2. `output-supervisor`, as the canonical rule source when chain-triggered.

Severity grouping: **CRITICAL** (any one failing → overall FAIL) vs **WARN**.

---

## CRITICAL（缺一個就 FAIL）

### Terminology + nomenclature

- [ ] **Uses "NHIRD via HWDC" or "MOHW integrated data platform"** — not legacy "LHID-only" framing for post-2016 work

### Mandatory deliverable contents (Part C)

- [ ] **Relevant ICD-10 / DRG / procedure codes** sourced from `icd_code_reference.md`, grouped by clinical scenario
- [ ] **Comparable published studies** listed as methodological templates, with PMID for each
- [ ] **Data limitations** explicitly stated for the proposed study
- [ ] **Lead-time estimate** of 6–9 months (HWDC 3–6mo + IRB 3–6mo) flagged in the feasibility scoring of any NHIRD-dependent candidate
- [ ] **Computation modality** stated (on-site vs federated)

### Caveats + honesty

- [ ] **Distinguishes "proposed" from "published"** for every NHIRD-related claim
- [ ] **POCUS-no-reimbursement caveat acknowledged** if research touches claims-based POCUS utilization (POCUS has no NHI reimbursement code → cannot be retrospectively detected from claims)
- [ ] **Cause-of-death detail** treated correctly — if the study needs CoD detail, the deliverable acknowledges this requires a separate application beyond the standard mortality flag
- [ ] **Cross-hospital raw imaging transfer** never proposed without governance framework

### Anti-fabrication

- [ ] **No invented NHIRD statistics or cohort sizes** without citing a published study
- [ ] **No retrospective POCUS-utilization analysis purely from claims** as a proposal
- [ ] **No timelines that ignore the 6–9 month HWDC + IRB lead time**

---

## WARN

### Methodological depth

- [ ] **Federation modality recommendation** is reasoned (matched to data sensitivity and multi-site requirement), not just listed
- [ ] **Comparable studies cited** are tagged with `[TRAINING-RECALL]` if web search was not invoked
- [ ] **Linkable databases** (Cancer Registry, Death Registry, Trauma Registry, etc.) explicitly named when applicable to the proposed cohort

### Stylistic

- [ ] Feasibility section structured: codes → templates → limitations → lead time → modality (in that order or labeled clearly)
- [ ] Code listings use consistent format (ICD-10 / ICD-9 distinction, version year if relevant)
