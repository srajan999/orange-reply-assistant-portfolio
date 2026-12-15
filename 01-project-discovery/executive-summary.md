# Executive summary

**Orange Reply Assistant** is an independently developed assistant for customer-support agents. This portfolio documents it as a full Business Analysis engagement. Final product baseline: **v5.11.0**.

## The problem
Agents repeatedly search for information, draft similar replies, build quotations by hand and compare packages inconsistently, often across several parallel chats. Management has no consolidated view of how internal tools are adopted. See [problem statement](problem-statement.md).

## The response
An assistant that prepares reviewable replies, builds quotations from approved prices, guides package comparison, accepts voice dictation, offers an offline library of approved wording, and records usage telemetry for a management dashboard. The agent reviews and sends every message. See [solution overview](../04-solution-design/solution-overview.md).

## What the analysis produced
- 10 business requirements, 30 functional and 10 non-functional requirements, 6 user stories, all traced to validation scenarios ([RTM](../02-business-analysis/requirements-traceability-matrix.md)).
- AS-IS and TO-BE process models with a gap analysis ([03-process-analysis](../03-process-analysis/)).
- A KPI framework with formal metric definitions and a 60-minute activity rule, tested against a synthetic dataset ([05-data-and-analytics](../05-data-and-analytics/)).
- A 12-case UAT plan, a risk register and a change-control process ([06](../06-testing-and-validation/), [07](../07-project-governance/)).

## What was observed, with its limits
- A package-data check found that 11 of 38 packages had no CBC-type test, which corrected a rule.
- Booking chats averaged about 10 minutes after the change, against an informal earlier estimate of about 20 minutes (about 100 chats, several agents). This is not a controlled study and is not claimed as a guaranteed improvement.
- 15 automated tests pass on synthetic data. UAT is planned, not executed. No stakeholder approval is claimed.

## What it demonstrates
Starting from the business problem rather than the technology, defining requirements before solutions, and measuring outcomes instead of assuming success. See [BA skills demonstrated](../09-portfolio-showcase/BA-skills-demonstrated.md).
