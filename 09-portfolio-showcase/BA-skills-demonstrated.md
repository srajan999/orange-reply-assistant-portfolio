# Business Analyst competencies demonstrated

Each competency points to an artefact you can open, not just a skill name.

| BA competency | Portfolio evidence | Artefact |
|---|---|---|
| Business problem analysis | Problem statement, hypotheses with measurement approaches, root cause analysis | [Problem statement](../01-project-discovery/problem-statement.md), [fishbone](../03-process-analysis/root-cause-analysis.md) |
| Stakeholder management | Stakeholder analysis, engagement approach, communication plan | [Stakeholders](../01-project-discovery/stakeholder-analysis.md), [communication plan](../07-project-governance/communication-plan.md) |
| Requirements elicitation | BRD with rationale, priority and validation per requirement | [BRD](../02-business-analysis/business-requirements-document.md) |
| Requirements management | RTM with status, test result, evidence and approval; change-control log | [RTM](../02-business-analysis/requirements-traceability-matrix.md), [change control](../07-project-governance/change-control.md) |
| Functional analysis | FRS (30 requirements) and use cases | [FRS](../02-business-analysis/functional-requirements.md), [use cases](../02-business-analysis/use-cases.md) |
| Non-functional analysis | NFRs with proposed targets marked as unvalidated | [NFRs](../02-business-analysis/non-functional-requirements.md) |
| Business rules | Eight rules with examples, trade-off and tests | [Business rules](../02-business-analysis/business-rules.md) |
| Process modelling | AS-IS and TO-BE flows, booking stages, data flows | [AS-IS](../03-process-analysis/as-is-process.md), [TO-BE](../03-process-analysis/to-be-process.md), [diagrams](../diagrams/) |
| Gap analysis | Ten gaps plus residual gaps, each tied to a requirement | [Gap analysis](../03-process-analysis/gap-analysis.md) |
| Agile analysis | Epics, user stories, measurable acceptance criteria | [Stories](../02-business-analysis/user-stories.md), [acceptance criteria](../02-business-analysis/acceptance-criteria.md) |
| Solution evaluation | Capability model, architecture, integration boundaries, v5.11.0 baseline | [Capabilities](../04-solution-design/capability-model.md), [architecture](../04-solution-design/high-level-architecture.md) |
| Data analysis | KPI framework, metric definitions, data dictionary, event taxonomy | [KPI framework](../05-data-and-analytics/KPI-framework.md), [metrics](../05-data-and-analytics/metric-definitions.md) |
| Dashboard requirements | Purpose, audience, filters, wireframe, expected values | [Dashboard requirements](../05-data-and-analytics/dashboard-requirements.md) |
| SQL understanding | SQL script (schema, seed data, five reports) that executes in SQLite and reproduces the workbook's reports on synthetic data | [`existing-demo/sql`](../existing-demo/sql/orange_quotation_report.sql) |
| Testing | UAT plan with 12 cases, 15 automated tests, defect process | [UAT plan](../06-testing-and-validation/UAT-plan.md), [UAT cases](../06-testing-and-validation/UAT-test-cases.md), [results](../06-testing-and-validation/automated-test-results.md) |
| Risk management | RAID log and 13-risk register with mitigations | [RAID](../07-project-governance/RAID-log.md), [risks](../07-project-governance/risk-register.md) |
| Governance | Safety statement, scope limits, change control, decision log | [Safety](../PORTFOLIO-SAFETY.md), [decision log](../07-project-governance/decision-log.md) |
| Benefits analysis | Benefits framework without ROI claims; measurement design | [Benefits](../08-business-outcomes/benefits-realisation.md), [methodology](../08-business-outcomes/measurement-methodology.md) |
| Communication | Executive summary, stakeholder documents, this showcase | [Executive summary](../01-project-discovery/executive-summary.md) |
| Critical thinking and honesty | Evidence levels; retracted figure; limitations | [Evidence register](../06-testing-and-validation/evidence-register.md), [limitations](../08-business-outcomes/limitations.md) |

## About the SQL claim

The script creates its tables and seed data and runs without error in SQLite (checked 2026-12-16). Its reports use synthetic data: the rule-test table records T1 to T10 only, and its package list has three rows. It demonstrates SQL ability; it is not an analysis of the real package list.

## Tools and methods used

Process modelling (Mermaid), requirements documentation, traceability, MoSCoW, user stories, UAT design, KPI design, Excel (formula-driven workbook), SQL (SQLite), JavaScript (demo and tests), Git and Markdown for documentation.
