# Orange Reply Assistant

**An AI-assisted customer operations and workflow analytics platform, documented as a complete Business Analysis case study.**

Independent business analysis, process improvement and digital transformation case study · Product baseline **v5.11.0 (final)** · Documentation-led portfolio · Production implementation is private.

---

## 1. Executive summary

Customer-support agents lose time to scattered information, repeated drafting and manual quotations, and management cannot see which internal tools are used. I identified these problems from frontline exposure, built an assistant to address them, and documented the whole engagement: problem, stakeholders, requirements, process redesign, architecture, analytics, validation, risks and benefits measurement.

This repository shows the **analysis**, not just the software. Start with the [executive summary](01-project-discovery/executive-summary.md) or the [interview walkthrough](09-portfolio-showcase/interview-walkthrough.md).

## 2. Business problem

Agents must understand each request, find the right information, confirm the business rule, prepare an accurate reply, and often build a quotation or recommend a package, across several chats at once. The larger opportunity was not typing faster. It was to **reduce fragmented information handling, improve consistency, support decisions and give management visibility.** → [problem statement](01-project-discovery/problem-statement.md)

## 3. Proposed solution

An assistant inside the agent's chat workflow that prepares reviewable replies, builds quotations from approved prices, guides package comparison, accepts voice dictation, provides an offline library of approved wording, and records usage telemetry for a management dashboard. The agent always reviews and sends. → [solution overview](04-solution-design/solution-overview.md)

## 4. Business capabilities

| # | Capability | Business purpose |
|---|---|---|
| 1 | Agent interaction layer | One place to work from during a chat |
| 2 | AI-assisted response preparation | Less repetitive drafting, with human review |
| 3 | Structured quotation assistance | Consistent totals; no invented prices |
| 4 | Package guidance | Make package options easy to compare |
| 5 | Voice interaction | Less manual typing where suitable |
| 6 | Offline articulation library | Approved wording without a live AI request |
| 7 | Usage telemetry | Defined events, defined meaning |
| 8 | Analytics and reporting | Adoption and feature use for management |

## 5. AS-IS versus TO-BE

| | AS-IS | TO-BE |
|---|---|---|
| Information | Searched by hand across references | Consolidated and approved sources, offline library |
| Reply | Constructed manually | Prepared with assistance, edited and sent by the agent |
| Quotation | Calculated by hand | Rule-based from configured prices; missing price reported, never guessed |
| Package decision | Compared by hand, inconsistently | Cheaper option shown only if it is genuinely cheaper |
| Visibility | None for tool adoption | Telemetry and aggregated dashboard |

→ [AS-IS](03-process-analysis/as-is-process.md) · [TO-BE](03-process-analysis/to-be-process.md) · [gap analysis](03-process-analysis/gap-analysis.md)

## 6. Architecture overview

```mermaid
flowchart LR
    A[Support agent] --> B[Assistant in chat workflow]
    B --> C[Rules engine: quotation and packages]
    B --> D[AI drafting layer]
    B --> E[Offline articulation library]
    B --> F[Usage telemetry]
    C --> G[(Approved prices and packages)]
    D -. rules decide facts .-> C
    F --> H[Analytics and dashboard]
    H --> I[Operations management]
```

![Solution context](assets/diagrams/solution-context.png)

→ [high-level architecture](04-solution-design/high-level-architecture.md) · [data flow](04-solution-design/data-flow.md)

## 7. Analytics and dashboard highlights

Defined KPIs, a 60-minute activity rule, a data dictionary and an event taxonomy, all tested against a **synthetic** dataset: 10 agents, 30 events, expected results worked out in advance (5 active, 4 inactive, 1 with no telemetry). Activity status is a telemetry indicator, not proof that someone is working. → [KPI framework](05-data-and-analytics/KPI-framework.md) · [metric definitions](05-data-and-analytics/metric-definitions.md) · [dashboard requirements](05-data-and-analytics/dashboard-requirements.md)

### Synthetic-data dashboard

Built from the synthetic dataset only (10 agents, 30 events, reference time 2026-01-15 12:00 UTC). It applies the 60-minute rule, marks the 59/60/61-minute boundary cases and shows the rejected-event case. It is a worked example, not the production dashboard.

![Synthetic analytics dashboard, light theme](assets/dashboard-mockups/dashboard-light.png)

Open [the interactive version](assets/dashboard-mockups/orange-reply-analytics-dashboard.html) locally to move the reference time. Dark theme and mobile views: [dark](assets/dashboard-mockups/dashboard-dark.png), [mobile](assets/dashboard-mockups/dashboard-mobile.png).

## 8. Requirements and documentation index

| Folder | Contents |
|---|---|
| [01-project-discovery](01-project-discovery/) | Executive summary, charter, context, problem, scope, assumptions, stakeholders |
| [02-business-analysis](02-business-analysis/) | BRD, FRS, NFRs, business rules, user stories, acceptance criteria, use cases, RTM, glossary |
| [03-process-analysis](03-process-analysis/) | AS-IS, TO-BE, gap analysis, root cause, process improvement |
| [04-solution-design](04-solution-design/) | Overview, capabilities, architecture, data flow, integrations, features, v5.11.0 baseline, AI layer |
| [05-data-and-analytics](05-data-and-analytics/) | Strategy, KPIs, dashboard, metrics, events, data dictionary, data quality, synthetic data |
| [06-testing-and-validation](06-testing-and-validation/) | Strategy, UAT plan and cases, requirements validation, defects, evidence register, test results |
| [07-project-governance](07-project-governance/) | RAID, risks, prioritisation, change control, communication, decisions, lessons |
| [08-business-outcomes](08-business-outcomes/) | Benefits, measurement method, limitations, future opportunities |
| [09-portfolio-showcase](09-portfolio-showcase/) | Highlights, BA skills, case study, interview walkthrough, presentation outline |
| [existing-demo](existing-demo/) | Runnable public demo of the quotation rules (synthetic data) |

## 9. Testing and validation approach

- **Executed:** 15 automated scenario tests on synthetic data (quotation rules and the AI reply guard): 15 passed, 0 failed. → [results](06-testing-and-validation/automated-test-results.md)
- **Planned, not executed:** 12 UAT scenarios with expected results. → [UAT plan](06-testing-and-validation/UAT-plan.md) · [UAT cases](06-testing-and-validation/UAT-test-cases.md)
- Every requirement traces to a story and a validation scenario. → [RTM](02-business-analysis/requirements-traceability-matrix.md)

## 10. Business outcomes and the limits of the evidence

| Claim | Evidence level |
|---|---|
| 11 of 38 packages had no CBC-type test, so an assumption in the pricing logic was wrong | Internal data check; only the count is shared |
| Booking chats averaged about 10 minutes after the change vs an informal estimate of about 20 minutes before (about 100 chats, several agents) | Author's own records; **not a controlled study**; the baseline was an estimate |
| Quotation rules behave as specified | Reproducible on synthetic data |
| Reduced search effort, better consistency, fewer errors, voice and analytics benefits | **Hypotheses**, each with a measurement approach |

No ROI or savings figure is claimed. → [benefits](08-business-outcomes/benefits-realisation.md) · [limitations](08-business-outcomes/limitations.md) · [evidence register](06-testing-and-validation/evidence-register.md)

## 11. Constraints and privacy statement

The production implementation is private. This repository holds documentation, synthetic data and an approved public demo only: no production code, credentials, endpoints, customer information, internal pricing or operating manuals, and no claim of formal stakeholder approval. → [portfolio safety](PORTFOLIO-SAFETY.md) · [assumptions and constraints](01-project-discovery/assumptions-and-constraints.md)

## 12. Business analysis skills demonstrated

Problem analysis · stakeholder management · requirements (BRD, FRS, NFR) · traceability · process modelling and gap analysis · user stories and acceptance criteria · data and KPI definition · dashboard requirements · SQL · UAT design · RAID and change control · benefits realisation. → [competency map with artefacts](09-portfolio-showcase/BA-skills-demonstrated.md)

## 13. Version and baseline

**Orange Reply Assistant v5.11.0 is the final, frozen product baseline.** This rebuild changes documentation only. See [baseline](04-solution-design/version-5.11.0-baseline.md) and the [changelog](CHANGELOG.md).

## 14. Status labels used in this repository

| Label | Meaning |
|---|---|
| **Demonstrated** | Covered by the synthetic demo and automated tests here |
| **Baseline claim** | Described by the author as part of v5.11.0; not evidenced in this public repo; to be validated |
| **Proposed** | A requirement or target to be validated before it is called implemented |

## 15. Run the public demo

Requires Node.js 18 or later. No dependencies.

```bash
cd existing-demo
npm test      # 15 scenario tests
npm run demo  # quotes a sample basket from synthetic data
```

The demo illustrates the quotation rules only. It is **not** the production system. → [existing-demo/README.md](existing-demo/README.md)
