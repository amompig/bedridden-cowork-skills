# Audit Checklist — pocus-em-domain

Used by **two consumers**:
1. The skill itself, as a final self-gate before delivery.
2. `output-supervisor`, as the canonical rule source when chain-triggered.

Severity grouping: **CRITICAL** (any one failing → overall FAIL) vs **WARN**.

---

## CRITICAL（缺一個就 FAIL）

### Modality + protocol identification (Step 1)

- [ ] **Specific POCUS modality identified** (FAST / eFAST / RUSH / BLUE / cardiac POCUS / lung ultrasound, etc.) — not generic "POCUS"
- [ ] **Modality choice matches the research question** — protocol's decision-impact aligns with the topic's downstream decision

### Guideline citation (Step 2)

- [ ] **Relevant guideline cited** from ACEP / WINFOCUS / EFSUMB / EAST (trauma) / TSEM (Taiwan) / ASE focused echo / ACR–AIUM joint statements
- [ ] **Guideline citation matches modality** (e.g., EAST for trauma protocols, BLUE protocol literature for lung)

### Operator dependency (Step 3)

- [ ] **Inter-rater κ values cited** for the relevant structures, with **study heterogeneity acknowledgment**
- [ ] **Training curve referenced** for the modality
- [ ] **Skill stratification preserved** — AI-augmentation framing accounts for who the user is (mid-level residents = sweet spot, not novices, not experts)

### Workflow + downstream decision (Step 4)

- [ ] **Workflow bottleneck or downstream clinical decision identified** — not just "useful for diagnosis"
- [ ] **Binding KPI named** (door-to-decision, missed-injury rate, time-to-OR, etc.) — measurable and ED-relevant
- [ ] **Downstream decision is specific** (admit / discharge / OR / fluid vs pressor / diuretic vs antibiotic)

### Pain-point framing (Step 5)

- [ ] **Part B pain points are categorized** into the three buckets: (i) operator-dependency (ii) workflow / throughput (iii) downstream decision
- [ ] **Each topic identifies 1–2 buckets** as primary impact thesis — topics that don't land on any bucket are flagged as fishing expeditions and either rescoped or dropped

### Equipment + access realities

- [ ] **Taiwan hospital-tier coverage variation** acknowledged — no assumption of universal POCUS availability
- [ ] **Handheld vs cart-based** distinction made when image-quality matters to the proposal
- [ ] **POCUS documentation gaps** acknowledged (many bedside scans not archived → affects retrospective study design)

### Anti-pattern

- [ ] **No generic "POCUS-is-useful" narrative** — every claim ties to a specific pain-point bucket
- [ ] **κ values never cited without acknowledging heterogeneity**

---

## WARN

### Language

- [ ] **Domain narrative in Chinese** by default (per project instruction's language rule); modality + protocol names stay in English

### Citation hygiene

- [ ] Citations tagged `[TRAINING-RECALL]` if web search not invoked
- [ ] Guidelines named with year/version when version differences matter (e.g., ACEP 2017 vs newer)

### Structural

- [ ] Pain points grouped under the three buckets with explicit headers, not interleaved
- [ ] Each pain point cites at least one source (literature or guideline)
