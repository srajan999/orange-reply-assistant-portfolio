# Risk register

Risks R-001 to R-010 follow the blueprint. R-011 to R-013 are added from gaps the author already identified. Impact and likelihood are the author's judgement, not measured.

| ID | Risk | Impact | Likelihood | Mitigation | Owner (proposed) | Status |
|---|---|---|---|---|---|---|
| R-001 | Confidential information exposed publicly | High | Low | Redaction and synthetic data; [publication checklist](../PORTFOLIO-SAFETY.md); Git-history scan before publishing | Project creator | Mitigated: history scanned 2026-12-16 (clean); repeat before each push |
| R-002 | AI produces unsupported information | High | Medium | Approved references and human review; price guard in the demo; no auto-send | Project creator / process owner | Open: guard not in production |
| R-003 | Incorrect quotation data | High | Medium | Price validation and calculation tests (T1 to T10); missing price shown as unavailable; source data reconciled at each change | Process owner | Mitigated in the demo; production depends on data source |
| R-004 | Dashboard activity is misinterpreted | Medium–High | Medium | Clear metric definitions; Active labelled telemetry-based; No telemetry shown separately; misuse guard in the [KPI framework](../05-data-and-analytics/KPI-framework.md) | Operations management | Mitigated by documentation |
| R-005 | Telemetry is incomplete | Medium | Medium | Data-quality monitoring and coverage metric ([framework](../05-data-and-analytics/data-quality-framework.md)) | Project creator | Open |
| R-006 | Portfolio overstates measured impact | High | Medium | Evidence-based claims; [evidence register](../06-testing-and-validation/evidence-register.md); explicit limits | Project creator | Mitigated; review each edit |
| R-007 | Public demo is confused with production product | Medium | Medium | Clear scope and version labelling; demo README; v5.11.0 stated throughout | Project creator | Mitigated |
| R-008 | Product scope expands beyond the final baseline | Medium | Medium | Formal [change control](change-control.md); v5.11.0 frozen | Project creator | Mitigated |
| R-009 | Unauthorised use of client branding | High | Low | Approval or neutral presentation; no logos; employer and client not named | Project creator | Mitigated |
| R-010 | External AI dependency becomes unavailable | Medium | Medium | Documented fallback and offline library where supported (BR-006) | Process owner | Mitigated if offline library works (UAT-006) |
| R-011 | Customer text sent to a model unmasked on the Groq reply path | High | Medium | Apply the same masking (T15) to that path through change control; until then, treat as a known gap | Compliance / process owner | **Open** |
| R-012 | Roll-up rule produces a higher price than the separate tests | Medium | Medium | Business decision on R1; document in [business rules](../02-business-analysis/business-rules.md) | Process owner | **Open decision** |
| R-013 | Handling-time claim read as a proven result | High | Medium | Present with sample, period, method and limits; never as controlled or guaranteed ([limitations](../08-business-outcomes/limitations.md)) | Project creator | Mitigated |

## Heat map

| | Low likelihood | Medium likelihood |
|---|---|---|
| **High impact** | R-001, R-009 | R-002, R-003, R-006, R-011, R-013 |
| **Medium–High impact** | | R-004 |
| **Medium impact** | | R-005, R-007, R-008, R-010, R-012 |

## Review

Reviewed whenever scope, data sources or public content change, and before any push to `main`. Changes are recorded in the [RAID log](RAID-log.md).
