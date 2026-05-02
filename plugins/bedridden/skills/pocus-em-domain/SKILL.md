---
name: pocus-em-domain
description: Use whenever the user is reasoning about emergency department point-of-care ultrasound (POCUS) — FAST / eFAST / RUSH / lung ultrasound / cardiac POCUS / BLUE protocol — including operator dependency, ED workflow, training curves, downstream clinical decisions, or pain-point framing for a research proposal. Trigger on phrases like "POCUS", "FAST exam", "eFAST", "RUSH protocol", "lung ultrasound", "cardiac POCUS", "B-line", "BLUE protocol", "ED ultrasound", "operator dependency", "AI augmentation in ED", "training curve", "ED workflow bottleneck", "急診超音波", "床邊超音波", "創傷超音波", "FAST 檢查", "肺部超音波", "心臟超音波 POCUS". Provides protocol references, guideline pointers (ACEP / WINFOCUS / EFSUMB / EAST / TSEM), inter-rater κ and training-curve data, ED workflow bottlenecks, downstream-decision impact mapping, equipment realities, and Part B pain-point framing structure. Do NOT trigger for: radiology / formal echo / non-ED ultrasound workflows; obstetric ultrasound; pure technical AI / methods questions without ED clinical bearing; consumer-facing health questions about ultrasound.
---

# POCUS / Emergency Medicine Domain Reference

This skill provides the clinical context needed when reasoning about ED ultrasound — typically for Part B (clinical pain points) of a research-ideation document, and for sanity-checking topic feasibility.

## When to use
- Writing Part B of a research proposal (clinical pain points)
- Sanity-checking whether an AI-augmentation idea fits real ED workflow
- Sourcing protocol details (FAST / eFAST / RUSH / lung / cardiac POCUS)
- Citing operator-dependency or training-curve evidence
- Identifying which clinical decision a topic should target

## Step 1: Identify the relevant POCUS modality
Read `references/protocols.md`. Each protocol (FAST, eFAST, RUSH, BLUE, cardiac POCUS) has different views, decision impact, and limitations. Pick the right one before framing the research question.

## Step 2: Cite the relevant guideline
Read `references/guidelines.md`. ACEP, WINFOCUS, EFSUMB, EAST (trauma), TSEM (Taiwan), ASE focused echo, ACR–AIUM joint statements.

## Step 3: Frame operator-dependency context
Read `references/operator_dependency.md`. Inter-rater κ values by structure, training curves by modality, skill stratification — including the rule that mid-level residents are the AI-augmentation sweet spot.

## Step 4: Identify the workflow bottleneck or downstream decision
Read `references/workflow_and_decisions.md`. Pick a binding KPI (door-to-decision, missed-injury rate, etc.) and a measurable downstream decision (admit / discharge / OR / fluid vs pressor / diuretic vs antibiotic).

## Step 5: Frame Part B pain points
Read `references/pain_point_framing.md`. Group findings into (i) operator-dependency, (ii) workflow / throughput, (iii) downstream decision. Each topic should pick 1–2 buckets as primary impact thesis. Topics that don't clearly land on any bucket are likely fishing expeditions.

## What to deliver
Part B of a research-ideation document: bulleted pain points with citations, sub-categorized into the three framing buckets. Domain narrative is in Chinese by default (per project instruction's language rule); modality and protocol names stay in English.

## Negative constraints
- Do not assume universal POCUS availability — coverage varies by hospital tier in Taiwan.
- Do not conflate research-grade machines with point-of-care reality (handheld vs cart-based has different image quality).
- Do not propose AI-augmentation studies that ignore operator-skill stratification — "does AI help?" depends entirely on who the user is.
- Do not assume universal POCUS documentation — many bedside scans are not archived.
- Do not cite κ values without acknowledging study heterogeneity.
- Do not write Part B as a generic POCUS-is-useful narrative — every claim must tie to a specific pain-point bucket.

## Step 6 (final): Output supervision (chain-triggered)

After producing Part B, **save it to a markdown file** in the user's working directory (if not already), then **invoke `output-supervisor`** with:

- `target_file`: absolute path to the saved markdown
- `source_skill`: `pocus-em-domain`

`output-supervisor` will read `references/audit_checklist.md` and independently verify modality identification, guideline citation, operator-dependency framing, workflow + downstream-decision specificity, and pain-point bucket categorization. Surface any CRITICAL FAIL items, propose fixes, and offer to apply them before delivery is final. Per `SKILL_STORAGE_RULES.md` §9, this step is mandatory.
