# Requirements validation

How well the requirements themselves meet the portfolio quality standard, and how far each is validated.

## 1. Quality standard checklist

| Standard | Result | Where |
|---|---|---|
| Every major requirement has a unique identifier | Met: BR-001 to BR-010, FR-001 to FR-030, NFR-001 to NFR-010, US-001 to US-006 | [BRD](../02-business-analysis/business-requirements-document.md) |
| Requirements connect to business objectives | Met | BRD rationale column; [objective map](../01-project-discovery/objectives-and-scope.md#5-objective-to-requirement-map) |
| User stories have measurable acceptance criteria | Met | [Acceptance criteria](../02-business-analysis/acceptance-criteria.md) |
| Requirements trace to validation scenarios | Met | [RTM](../02-business-analysis/requirements-traceability-matrix.md) |
| AS-IS and TO-BE clearly distinguished | Met | [AS-IS](../03-process-analysis/as-is-process.md), [TO-BE](../03-process-analysis/to-be-process.md) |
| KPIs have formal definitions | Met | [Metric definitions](../05-data-and-analytics/metric-definitions.md) |
| Data limitations documented | Met | [Data quality](../05-data-and-analytics/data-quality-framework.md), [limitations](../08-business-outcomes/limitations.md) |
| Risks have mitigations | Met | [Risk register](../07-project-governance/risk-register.md) |
| Assumptions separated from verified facts | Met | [Assumptions](../01-project-discovery/assumptions-and-constraints.md) |
| Product capabilities distinguished from proposed | Met via status labels | [FRS](../02-business-analysis/functional-requirements.md) |
| Screenshots approved and sanitised | Met by absence: none published | [Screenshots](../assets/redacted-screenshots/README.md) |
| Synthetic data clearly labelled | Met | [Synthetic data](../05-data-and-analytics/synthetic-data/README.md) |
| Baseline consistently v5.11.0 | Met | [Baseline](../04-solution-design/version-5.11.0-baseline.md) |
| No confidential implementation detail | Met; Git history (10 commits) scanned 2026-12-16 with no findings | [Safety](../PORTFOLIO-SAFETY.md) |
| Quantitative claims have evidence or limitations | Met | [Evidence register](evidence-register.md) |

## 2. Coverage

| Check | Count |
|---|---|
| Business requirements | 10 |
| With at least one functional requirement | 10 |
| With at least one user story | 10 |
| With at least one UAT scenario | 10 |
| Functional requirements | 30 |
| FRs mapped to a business requirement | 30 |
| UAT scenarios | 12 |
| UAT scenarios traced to a requirement | 12 |

## 3. Validation status by requirement

| Status | Requirements |
|---|---|
| Demonstrated on synthetic data | BR-003, BR-004 (and parts of BR-010) |
| Baseline claim, awaiting UAT | BR-001, BR-002, BR-005, BR-006, BR-007 |
| Proposed, awaiting confirmation and UAT | BR-008, BR-009 |

**Approved by a stakeholder: none.** The approval column of the RTM reads "None claimed".

## 4. Open validation items

1. Confirm the real v5.11.0 event names against the [taxonomy](../05-data-and-analytics/event-taxonomy.md).
2. Confirm the 60-minute rule and whether exactly 60 minutes is Active (A-6).
3. Execute the UAT scenarios and update the RTM.
4. Repeat the Git-history scan before each publication (first scan 2026-12-16, clean).
