# Testing strategy

The project shows that requirements can be turned into testable scenarios, and it separates what has been tested from what is only planned.

## 1. Layers

| Layer | What it checks | Where | Status |
|---|---|---|---|
| Automated scenario tests | Quotation rules and the AI reply guard on synthetic data | `existing-demo/tests`; [results](automated-test-results.md) | **Executed**: 15 passed, 0 failed |
| Workbook check | The same rules in a formula-driven Excel model with an independent recount | `existing-demo/analysis/Orange_Reply_Dashboard.xlsx` | Executed (author) |
| User Acceptance Testing | Requirements in realistic use | [UAT plan](UAT-plan.md), [cases](UAT-test-cases.md) | **Planned, not executed** |
| Dataset reconciliation | Dashboard counts vs synthetic source | UAT-011 | Expected values defined; not executed |
| Publication review | No sensitive content in public assets | [Safety statement](../PORTFOLIO-SAFETY.md), UAT-012 | Partly applied |

## 2. Principles

1. Every requirement has at least one validation scenario ([requirements validation](requirements-validation.md)).
2. Expected results are written **before** execution.
3. Executed tests and proposed tests are never mixed in one count.
4. Synthetic data only in public; results say so.
5. A test that passes on synthetic data proves the rule, not that production behaves the same.

## 3. Types of evidence

| Level | Meaning | Example |
|---|---|---|
| E1 Reproducible | Anyone can re-run and get the same result | `npm test` |
| E2 Author record | Recorded by the author; not independently checked | Handling-time figure |
| E3 Planned | Defined but not run | UAT cases |
| E4 Hypothesis | Stated, no data yet | H1 to H5 |

These levels are used in the [evidence register](evidence-register.md).

## 4. What is not tested

| Item | Reason |
|---|---|
| Real-chat reply quality | Not measured |
| Live price and package services | Not part of the public demo |
| Voice, offline library, dashboard in v5.11.0 | Baseline claims; need UAT |
| Performance targets | Proposed, unmeasured (NFR-002) |
