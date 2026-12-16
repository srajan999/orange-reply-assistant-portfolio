# Requirements Traceability Matrix (RTM)

The RTM connects objective, requirement, story and validation, and records status, test result, evidence and approval. **No approval is claimed for any row.**

"UAT not executed" means the scenario is planned ([UAT cases](../06-testing-and-validation/UAT-test-cases.md)). Automated test IDs (T1 to T15) are synthetic-data tests ([results](../06-testing-and-validation/automated-test-results.md)).

| Requirement | Business objective | Functional | Non-functional | Story | Validation | Status | Test result | Evidence reference | Approval |
|---|---|---|---|---|---|---|---|---|---|
| BR-001 | Reduce information-search effort (OBJ-1) | FR-004, FR-017, FR-024, FR-025 | NFR-001 | US-001 | UAT-001 | Baseline claim | UAT not executed | [FRS](functional-requirements.md) | None claimed |
| BR-002 | Improve response preparation (OBJ-1, OBJ-2) | FR-001 to FR-006, FR-029 | NFR-010 | US-001 | UAT-002 | Baseline claim | UAT not executed; guard T11, T12, T14 pass (demo) | [AI layer](../04-solution-design/ai-layer.md) | None claimed |
| BR-003 | Standardise quotations (OBJ-3) | FR-007 to FR-010, FR-026, FR-027 | NFR-008 | US-002 | UAT-003 | Demonstrated | T1 to T4, T9, T10 pass; UAT not executed | [Business rules](business-rules.md) | None claimed |
| BR-004 | Support package guidance (OBJ-4) | FR-011 to FR-013, FR-028 | NFR-008 | US-003 | UAT-004 | Demonstrated | T5 to T8 pass; UAT not executed | [Business rules](business-rules.md) | None claimed |
| BR-005 | Support voice input (OBJ-6) | FR-014 to FR-016 | NFR-003, NFR-007 | US-004 | UAT-005 | Baseline claim | UAT not executed | [Use case UC-04](use-cases.md) | None claimed |
| BR-006 | Maintain offline access (OBJ-5) | FR-017, FR-018 | NFR-003 | US-001 | UAT-006 | Baseline claim | UAT not executed | [Use case UC-05](use-cases.md) | None claimed |
| BR-007 | Improve usage visibility (OBJ-7, OBJ-8) | FR-019, FR-020 | NFR-009 | US-005 | UAT-007 | Baseline claim | UAT not executed | [Event taxonomy](../05-data-and-analytics/event-taxonomy.md) | None claimed |
| BR-008 | Define activity status (OBJ-8) | FR-021, FR-022, FR-023 | NFR-009 | US-005 | UAT-008, UAT-009, UAT-010 | Proposed | UAT not executed; expected results worked out on synthetic data | [Metric definitions](../05-data-and-analytics/metric-definitions.md) | None claimed |
| BR-009 | Feature adoption analysis (OBJ-7, OBJ-8) | FR-019, FR-020 | NFR-009 | US-005 | UAT-007, UAT-011 | Proposed | UAT not executed | [KPI framework](../05-data-and-analytics/KPI-framework.md) | None claimed |
| BR-010 | Governance for customer data and AI content (OBJ-9) | FR-005, FR-006, FR-012, FR-023, FR-030 | NFR-004, NFR-005, NFR-010 | US-006, US-001 | UAT-002, UAT-012 | Demonstrated in part | T11 to T15 pass (demo); UAT not executed | [Risk register](../07-project-governance/risk-register.md) | None claimed |

BR-001 to BR-008 follow the blueprint's matrix, extended with the supplementary functional requirements (FR-024 to FR-030), NFRs and statuses. BR-009 and BR-010 are added so that every business requirement is traced.

## Coverage check

| Check | Result |
|---|---|
| Every BR has at least one FR | Yes (10 of 10) |
| Every BR has a story | Yes (10 of 10) |
| Every BR has a UAT scenario | Yes (10 of 10) |
| Every FR maps to a BR | Yes (FR-001 to FR-030) |
| UAT scenarios not yet traced to a BR | None |

The coverage check is repeated in [requirements validation](../06-testing-and-validation/requirements-validation.md).

## Diagram

![Traceability chain from objectives to evidence](../assets/diagrams/requirements-traceability.png)

Source: [requirements-traceability.mmd](../diagrams/requirements-traceability.mmd).
