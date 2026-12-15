# Measurement methodology

How the benefits would be measured properly. This is a plan; none of it has been carried out.

## 1. Design choices

| Question | Recommended approach | Why |
|---|---|---|
| Baseline | Record handling time for a comparable period **before** any change | The 20-minute figure was an estimate |
| Comparison | Same agents, comparable chat mix and time of week | Removes differences between people and workload |
| Statistic | Median and an interquartile range, plus the mean | A few very long chats distort an average |
| Sample size | Agree a minimum before starting (for example at least 100 chats per period) and stay with it | Avoids stopping when the result looks good |
| Period | At least two comparable weeks per condition | Covers weekly rhythm |
| Unit | One chat from first customer message to booking confirmation | Matches the booking workflow |
| Timing source | System timestamps, not memory | Removes recall bias |
| Segmentation | By chat type (single test, multiple tests, package) | Roll-up and package rules affect only some chats |
| Confounders | Record staffing, campaigns, price changes, outages | They move handling time too |
| Reporting | Sample size, period, method, limits next to every figure | Portfolio standard |

## 2. Measures

| Benefit | Calculation | Data needed |
|---|---|---|
| Handling time | Confirmation timestamp minus first message, median per condition | Chat timestamps |
| Quotation completion time | Quote shared minus tests identified | Timestamped samples |
| Quotation accuracy | Quotes later corrected ÷ quotes shared | Correction log |
| Package guidance consistency | Eligible baskets where the cheaper option was shown ÷ eligible baskets | Basket log |
| Reply consistency | Mean rubric score on a random sample | Rubric below |
| Adoption | Eligible agents with qualifying usage ÷ eligible agents | Telemetry |
| Feature adoption | Per feature, as in [metric definitions](../05-data-and-analytics/metric-definitions.md) | Telemetry |

## 3. Reply quality rubric (proposed)

Score each sampled reply 0, 1 or 2 per item; two reviewers; agree disagreements.

| Item | 2 | 1 | 0 |
|---|---|---|---|
| Accuracy of facts and prices | All correct and sourced | Minor slip | Wrong or invented |
| Completeness | Answers the question and next step | Partial | Missing key information |
| Clarity and tone | Clear, polite | Acceptable | Confusing or curt |
| Policy compliance | Within approved wording | Minor deviation | Breach |

## 4. Statistical care

- Report an interval, not only a point.
- Do not call a change significant on a handful of chats.
- If the groups are not matched, say so and avoid causal wording ("observed", not "caused").

## 5. Evidence rules

Every figure is entered in the [evidence register](../06-testing-and-validation/evidence-register.md) with its level. Anything unmeasured stays labelled a hypothesis.

## 6. Ethical and privacy rules

Use pseudonymous agent IDs. Do not publish chat content. Aggregate before publishing. Use measurement for learning about the tool, not to rank people ([risk R-004](../07-project-governance/risk-register.md)).
