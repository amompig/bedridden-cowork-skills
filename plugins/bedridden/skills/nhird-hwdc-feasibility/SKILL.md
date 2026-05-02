---
name: nhird-hwdc-feasibility
description: Use whenever the user is assessing feasibility, designing protocols, or sourcing codes for studies that depend on Taiwan NHIRD (National Health Insurance Research Database) accessed via HWDC (Health and Welfare Data Science Center). Trigger on phrases like "NHIRD", "HWDC", "Taiwan claims data", "claims-linked outcomes Taiwan", "ICD codes for ED", "IRB lead time Taiwan", "MOHW data platform", "trauma registry linkage Taiwan", "健保資料", "健保資料庫", "健保申請流程", "外傷登錄串接", "衛福部資料平台", "資料申請時程", "ICD-10 急診碼". Provides ICD-10 reference tables grouped by clinical scenario, HWDC + IRB lead-time estimates (typically 6–9 months total), methodological templates from comparable published studies, federation modality recommendations, and known caveats (notably that POCUS has no NHI reimbursement code). Do NOT trigger for: non-Taiwan claims data (Medicare / MIMIC / eICU have separate protocols); pure imaging studies without claims linkage; clinical trial registry questions unrelated to NHIRD; non-Taiwan health regulatory matters.
---

# Taiwan NHIRD / HWDC Feasibility Reference

This skill provides the codes, processes, lead times, and caveats needed to assess feasibility of any study that uses Taiwan health insurance claims data via HWDC — typically Part C of a research-ideation document.

## When to use
- Designing a study requiring NHIRD outcomes linkage
- Sourcing ICD-10 / DRG / procedure codes for an ED-related cohort
- Estimating HWDC + IRB lead time for a research timeline
- Identifying methodological templates from comparable published studies
- Discussing federated learning vs on-site computation modality

## Step 1: Apply current nomenclature
Use "NHIRD via HWDC" or "MOHW integrated data platform". Avoid legacy "LHID-only" framing unless citing pre-2016 work.

## Step 2: Estimate access lead time
Read `references/access_process.md`. Standard answer: HWDC application 3–6 months + IRB 3–6 months (parallel) = **6–9 months total** before first query. Always flag this in the feasibility scoring of any candidate that depends on NHIRD.

## Step 3: Source ICD / procedure codes for the cohort
Read `references/icd_code_reference.md`. Codes grouped by clinical scenario (trauma, cardiac / dyspnea, lung, shock, ED encounter identification, linkable databases).

## Step 4: Cite methodological templates
Read `references/methodological_templates.md`. List comparable published NHIRD studies as template; tag `[TRAINING-RECALL]` if web search not invoked.

## Step 5: Disclose caveats
Read `references/caveats_and_constraints.md`. Most important caveat for ED ultrasound research: **POCUS has no NHI reimbursement code** — workarounds detailed in the reference.

## What to deliver
A Part C feasibility section containing: relevant codes, comparable published studies (with PMID), data limitations, lead-time estimate, computation modality (on-site vs federated). Every NHIRD-related claim distinguishes "proposed" from "published".

## Negative constraints
- Do not invent NHIRD statistics or specific cohort sizes without citing a published study.
- Do not propose retrospective POCUS-utilization analysis purely from claims (POCUS uncoded — will fail peer review).
- Do not propose timelines that ignore the 6–9 month HWDC + IRB lead time.
- Do not propose raw imaging data transfer across hospitals without governance framework.
- Do not assume cause-of-death detail is included in the standard mortality flag — it requires a separate application.

## Step 6 (final): Output supervision (chain-triggered)

After producing Part C, **save it to a markdown file** in the user's working directory (if not already), then **invoke `output-supervisor`** with:

- `target_file`: absolute path to the saved markdown
- `source_skill`: `nhird-hwdc-feasibility`

`output-supervisor` will read `references/audit_checklist.md` and independently verify nomenclature, mandatory deliverable contents (codes / templates / limitations / lead-time / modality), POCUS-no-reimbursement caveat, and anti-fabrication rules. Surface any CRITICAL FAIL items, propose fixes, and offer to apply them before delivery is final. Per `SKILL_STORAGE_RULES.md` §9, this step is mandatory.
