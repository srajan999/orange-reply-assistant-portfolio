# Benefits realisation framework

This project **does not make unsupported ROI claims.** No cost, revenue, headcount or savings figure appears anywhere. Instead it defines how each benefit would be measured, what evidence is needed, and what exists today.

## 1. Benefits and measures

| Benefit area | Proposed measure | Evidence required | Hypothesis | Evidence today |
|---|---|---|---|---|
| Response preparation | Average preparation time per reply | Comparable observations, before and after | H2 | None |
| Quotation efficiency | Average quotation completion time | Timestamped samples | H3 | None for time. Rule behaviour tested on synthetic data |
| Consistency | Quality review results | A defined quality rubric applied to a sample of replies | H2 | None |
| Adoption | Eligible agents using the solution | Valid usage telemetry | H6 | Definition and synthetic example only |
| Feature utilisation | Usage by feature | Event records | H5, H6 | Definition and synthetic example only |
| Operational visibility | Reporting coverage | Dashboard and source reconciliation | H6 | Planned (UAT-011) |
| Handling time (overall) | Median booking-chat handling time | Timestamped chats, matched agents and mix | H7 | Owner-observed comparison below; not controlled |

## 2. The one existing observation

| Item | Detail |
|---|---|
| What | Average booking-chat handling time |
| Before | About 20 minutes: an **informal estimate**, not a measured baseline |
| After | About 10 minutes |
| Sample | About 100 chats, handled by several agents |
| Period | Not recorded precisely |
| Collection method | The author's own records |
| Limitations | The baseline was never measured; chat mix, complexity, agents and period may differ; no control group; one team; the tool is one of several things that may have changed |

It is reported with this context. **It is not a controlled experiment and not a guaranteed productivity improvement.** See [limitations](limitations.md) and [measurement methodology](measurement-methodology.md).

## 3. Benefit tracking template

| Benefit | Baseline (value, date, n) | Target (proposed, needs agreement) | Measure | Source | Frequency | Owner | Result | Evidence level |
|---|---|---|---|---|---|---|---|---|
| Handling time | Not measured | To be agreed | Median minutes | Chat timestamps | Monthly | Operations management | None | E4 |
| Quotation completion time | Not measured | To be agreed | Mean seconds | Timestamped samples | Monthly | Team leader | None | E4 |
| Reply consistency | Not measured | To be agreed | Rubric score | Sampled replies | Quarterly | Team leader | None | E4 |
| Adoption | Not measured | To be agreed | Eligible agents with usage ÷ eligible agents | Telemetry | Weekly | Operations management | Synthetic only | E1 for the definition |

Targets are blank on purpose: they are for the business to set.

## 4. What counts as a realised benefit

A benefit is realised only when the measure, baseline and result are recorded with sample size, period, method and limits, and the result is better than the baseline by more than the variation expected between comparable periods. Until then it is a hypothesis.
