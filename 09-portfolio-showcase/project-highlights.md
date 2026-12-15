# Project highlights

For a reader with two minutes.

## The project in one paragraph

I worked in a customer-support environment, saw agents repeating lookups, drafts and calculations while management could not see tool use, built an AI-assisted assistant, and documented the engagement as a full Business Analysis case study: problem, stakeholders, requirements, process redesign, architecture, analytics, validation, risks and benefits measurement.

## Five things worth looking at

| # | Highlight | Why it shows BA thinking | Link |
|---|---|---|---|
| 1 | **A wrong assumption caught by checking the data**: a rule assumed every package contained a CBC-type test; 11 of 38 did not | Validating assumptions against data, correcting a published figure (17 was wrong) | [Root cause](../03-process-analysis/root-cause-analysis.md) |
| 2 | **A trade-off surfaced for the business, not decided by me**: roll-up lowers some quotes and raises others (Rs 600 higher in one scenario) | Separating analysis from decision ownership | [Business rules](../02-business-analysis/business-rules.md) |
| 3 | **Requirements traced end to end**: objective → BR → FR/NFR → story → UAT → evidence | Traceability and coverage checks | [RTM](../02-business-analysis/requirements-traceability-matrix.md) |
| 4 | **A metric defined before it was drawn**: "Active" = telemetry within 60 minutes, with boundary cases at 59, 60 and 61 minutes in a synthetic dataset | Metric definitions, data quality, honest limits | [Metric definitions](../05-data-and-analytics/metric-definitions.md) |
| 5 | **Honest evidence**: tested vs planned vs hypothesis, labelled everywhere; no ROI claim | Benefits realisation without overclaiming | [Evidence register](../06-testing-and-validation/evidence-register.md) |

## By the numbers (scope of the documentation)

| Item | Count |
|---|---|
| Business requirements | 10 |
| Functional requirements | 30 |
| Non-functional requirements | 10 |
| User stories | 6 |
| UAT scenarios (planned) | 12 |
| Automated tests (passing, synthetic) | 15 |
| Risks logged | 13 |
| Synthetic dataset | 10 agents, 30 events |

## What the evidence does and does not say

- **Observed:** booking chats averaged about 10 minutes after the change vs an informal estimate of about 20 before (about 100 chats, several agents). Not controlled.
- **Not claimed:** causation, productivity percentages, savings, stakeholder approval, production behaviour beyond what the author states.

See [limitations](../08-business-outcomes/limitations.md).
