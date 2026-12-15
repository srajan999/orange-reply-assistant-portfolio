# Future opportunities

These are **opportunities, not commitments.** v5.11.0 is frozen, so every item below would start as a [change request](../07-project-governance/change-control.md), and none is approved.

## 1. Close known gaps (highest value)

| Opportunity | Closes | Source |
|---|---|---|
| Add a numeric price guard to the production reply path | R-002, I-1, L9 | [Gap analysis](../03-process-analysis/gap-analysis.md) |
| Apply masking to the Groq reply path | R-011, I-2, L10 | Same |
| Decide the roll-up rule and implement the decision | R-012, L11 | [Business rules](../02-business-analysis/business-rules.md) |
| Document supported browsers | I-5, L12 | [Integration overview](../04-solution-design/integration-overview.md) |

## 2. Strengthen the evidence

| Opportunity | Value |
|---|---|
| Run the UAT and update the RTM | Turns baseline claims into evidence |
| Run a planned before-and-after measurement | Replaces the informal baseline |
| Confirm the real event names and activity rule | Validates the analytics framework |
| Repeat the Git-history scan before each publication | Keeps the checklist current (first scan 2026-12-16 found nothing) |

## 3. Possible improvements to the solution (to be justified by evidence first)

| Idea | Why it might help | What would justify it |
|---|---|---|
| Adoption trend views over several periods | Shows whether use grows | At least several periods of real telemetry |
| Training prompts based on underused features | Targets support | Adoption data and agent feedback |
| Reply-quality sampling built into the workflow | Makes consistency measurable | UAT results on the rubric |
| Clear review of the package threshold | Sets it from data | Basket data by threshold |

## 4. What would not be pursued without a business case

Anything that changes pricing, adds medical interpretation, sends messages automatically, or collects customer content in telemetry. These conflict with the portfolio's scope and controls.
