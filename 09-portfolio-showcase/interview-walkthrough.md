# Interview walkthrough

A guide for talking through the project in 2, 5 and 10 minutes, with likely questions. Answers stay inside the evidence.

## 2-minute version

"In a customer-support team I saw agents repeating the same lookups, drafts and quote calculations, and managers couldn't see tool use. I built an assistant, and I documented it as a BA engagement: problem, requirements, AS-IS and TO-BE, KPIs, test scenarios and risks. The principle was that rules decide facts, the model writes wording, and the agent sends. After the change, booking chats averaged about 10 minutes against an informal estimate of about 20 before. That's an observation across about 100 chats, not a controlled study, and I say so in the repo."

## 5-minute structure

1. The problem and why it wasn't "type faster" ([problem statement](../01-project-discovery/problem-statement.md)).
2. Stakeholders, and who I did not claim approval from ([stakeholders](../01-project-discovery/stakeholder-analysis.md)).
3. One requirement end to end: BR-003 → FR-007 to FR-010 → US-002 → UAT-003 → T10 ([RTM](../02-business-analysis/requirements-traceability-matrix.md)).
4. The CBC assumption check: 11 of 38, and the corrected 17 ([root cause](../03-process-analysis/root-cause-analysis.md)).
5. Defining "Active" at 60 minutes, with boundary cases ([metrics](../05-data-and-analytics/metric-definitions.md)).
6. Limits: what is tested, what is planned, what is hypothesis ([evidence register](../06-testing-and-validation/evidence-register.md)).

## Likely questions

| Question | Answer, in short | Backing |
|---|---|---|
| How do you know it helped? | I observed about 10 minutes vs an informal estimate of about 20, but it's not controlled. To prove it I'd measure a baseline first, then compare matched agents and chat types | [Methodology](../08-business-outcomes/measurement-methodology.md) |
| What was your role? | I was the project creator: analysis, design and documentation. I don't claim a formal enterprise team or sign-offs | [Stakeholders](../01-project-discovery/stakeholder-analysis.md) |
| What would you do differently? | Measure the baseline before changing anything; add the price guard and full masking in production | [Lessons](../07-project-governance/lessons-learned.md) |
| How do you handle a requirement you can't evidence? | I label it Baseline claim or Proposed and plan the test | [FRS](../02-business-analysis/functional-requirements.md) |
| Why is "inactive" not "not working"? | Status comes from events received; network, browser or device issues change it. So "No telemetry" is its own state | [Limitations](../08-business-outcomes/limitations.md) |
| Is the code in the repo your product? | No. The demo shows the quotation rules on synthetic data. Production is private | [Baseline](../04-solution-design/version-5.11.0-baseline.md) |
| How do you prioritise? | MoSCoW, with data protection and quote correctness ahead of convenience | [Prioritisation](../07-project-governance/prioritisation.md) |
| What was the hardest decision? | Roll-up: it lowers some quotes and raises others. I showed the trade-off and left the decision to the process owner | [Business rules](../02-business-analysis/business-rules.md) |
| Tell me about a mistake | I'd said 17 packages lacked a CBC-type test; recounting gave 11 of 38. I corrected it everywhere | [Root cause](../03-process-analysis/root-cause-analysis.md) |
| SQL? | A script with schema, seed data and five reports that runs in SQLite and matches the workbook, on synthetic data | [SQL](../existing-demo/sql/orange_quotation_report.sql) |

## STAR example: the CBC assumption

- **Situation:** pricing logic needed to know whether a package covered a CBC-type test.
- **Task:** make the coverage rule correct.
- **Action:** recounted the internal package list against the assumption that every package had one.
- **Result:** 11 of 38 did not, so the rule was made explicit and tested (T5), and a wrong earlier figure was withdrawn.

## Things not to say

"It saved the company money." "It increased productivity by 50%." "The client approved it." "It's in production everywhere." None is supported.
