# Case study: Orange Reply Assistant

*An independent Business Analysis and digital operations case study. Baseline v5.11.0. Production implementation is private.*

## 1. Situation

I was working in a customer-support setting where agents handled booking chats for a diagnostic-lab service, several at a time. Each chat needed the customer's city, the tests they wanted, a correct price, and a package-or-individual decision.

## 2. Problem

Agents searched for information by hand, typed similar replies repeatedly, calculated quotes manually, and compared packages inconsistently. Management had no view of how internal tools were used. The problem was not typing speed. It was fragmented information handling, inconsistency and missing visibility. → [Problem statement](../01-project-discovery/problem-statement.md)

## 3. Approach

I started with the problem and stakeholders, not the technology.

1. **Discovery and analysis**: described the AS-IS workflow, listed friction points, built a fishbone ([AS-IS](../03-process-analysis/as-is-process.md), [root cause](../03-process-analysis/root-cause-analysis.md)).
2. **Requirements**: wrote business requirements with rationale and priority, then functional and non-functional requirements, then stories with measurable criteria ([BRD](../02-business-analysis/business-requirements-document.md)).
3. **Solution definition**: designed the TO-BE workflow with one principle: rules decide the facts, the model writes the words, the agent sends ([TO-BE](../03-process-analysis/to-be-process.md), [AI layer](../04-solution-design/ai-layer.md)).
4. **Validation**: traced every requirement to a test scenario; ran automated tests on synthetic data; planned UAT ([RTM](../02-business-analysis/requirements-traceability-matrix.md)).
5. **Measurement**: defined KPIs and a 60-minute activity rule, and tested the definitions against a synthetic dataset ([KPI framework](../05-data-and-analytics/KPI-framework.md)).
6. **Governance**: logged risks, scope controls and privacy rules; kept the public demo separate from production ([risks](../07-project-governance/risk-register.md)).

## 4. Solution

An assistant that prepares reviewable replies, builds quotations from approved prices, guides package comparison, accepts voice dictation, offers an offline library of approved wording, and records usage telemetry for a dashboard. → [Solution overview](../04-solution-design/solution-overview.md)

## 5. Findings worth noting

| Finding | What it shows |
|---|---|
| 11 of 38 packages had no CBC-type test, so a rule's assumption was wrong | Check assumptions against data. An earlier count of 17 was wrong and was corrected |
| The roll-up rule can raise a quote as well as lower it | A rule's trade-off belongs to the business to decide |
| A prompt that says "do not invent prices" is not a control | A numeric guard is |
| Masking did not cover every path to a model | List every place data leaves the system |

## 6. Outcomes, with their limits

Observed: booking chats averaged about 10 minutes after the change, against an informal estimate of about 20 before (about 100 chats, several agents). This is not a controlled study and is not claimed as proof or as a guaranteed improvement. Other benefits are hypotheses with a measurement plan. → [Benefits](../08-business-outcomes/benefits-realisation.md), [limitations](../08-business-outcomes/limitations.md)

## 7. What I would do next

Run the UAT, measure a proper baseline, confirm the real event names and the activity rule, and bring the open decisions to the process owner. → [Future opportunities](../08-business-outcomes/future-opportunities.md)

## 8. What this demonstrates

Understanding the business problem before proposing technology, defining requirements before evaluating solutions, and measuring outcomes instead of assuming success.
