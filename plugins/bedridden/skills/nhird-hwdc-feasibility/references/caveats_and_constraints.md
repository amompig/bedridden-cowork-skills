# Standard caveats and negative constraints for NHIRD-linked proposals

## CRITICAL: POCUS has no NHI reimbursement code

This is the single most important caveat for any ED-ultrasound research that uses NHIRD.

**Implication**: imaging utilization at the POCUS level is **not directly identifiable from claims**.

### Workarounds
1. **Prospective registry** with on-site annotation (cleanest, slowest)
2. **Hospital-side PACS / RIS metadata linkage** (single-center, faster)
3. **Federated annotation** across centers (multi-center, no raw transfer)
4. **Reframe** as "formal imaging utilization pattern" using CXR + formal echo + CT codes (loses POCUS specificity but salvages claims-only studies)

Always disclose this caveat explicitly in Part C of any POCUS-related NHIRD proposal.

## Other standard caveats to flag

1. **ICD coding granularity** varies by hospital coding habits — sensitivity analysis required
2. **Cause-of-death detail** requires a separate HWDC application beyond the standard mortality flag
3. **Imaging studies** (CXR, formal echo, CT) have codes; **POCUS does NOT**
4. **Drug exposure** available via NHI pharmacy claims; OTC and self-pay are not captured
5. **Procedures performed but not billed** (e.g., bedside POCUS, in-hospital observations not coded) are invisible
6. **Inter-hospital transfer** patients may have fragmented records — handle carefully
7. **Cross-database linkage** (NHIRD + Cancer Registry + Death Registry) requires explicit approval per database

## Negative constraints

- DO NOT invent NHIRD statistics or claim specific cohort sizes without citing a published study
- DO NOT propose retrospective POCUS-utilization analysis purely from claims (will fail at peer review — POCUS is uncoded)
- DO NOT propose timelines that ignore the 6–9 month HWDC + IRB lead time
- DO NOT propose raw imaging data transfer across hospitals without governance framework
- DO NOT assume cause-of-death detail is included in standard mortality flag
- DO NOT use NHIRD data to support causal claims without instrumental variable / propensity weighting / sensitivity analysis
