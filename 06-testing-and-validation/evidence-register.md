# Evidence register

Every quantitative or factual claim in the portfolio is listed with its evidence level. Levels are defined in the [testing strategy](testing-strategy.md#3-types-of-evidence): **E1** reproducible, **E2** author record, **E3** planned, **E4** hypothesis.

| ID | Claim | Where stated | Level | Evidence and limits |
|---|---|---|---|---|
| EV-01 | 15 automated scenario tests pass, 0 fail | README, [test results](automated-test-results.md) | E1 | `cd existing-demo && npm test`. Synthetic data; tests the demo rules and guard, not production |
| EV-02 | 11 of 38 packages had no CBC-type test | README, [root cause](../03-process-analysis/root-cause-analysis.md) | E2 | Author's recount of the internal list. The list is not published; an earlier count of 17 was wrong |
| EV-03 | Booking chats averaged about 10 minutes after the change | README, [process improvement](../03-process-analysis/process-improvement.md) | E2 | About 100 chats, several agents, author's records. Not a controlled study |
| EV-04 | Before the change, handling took about 20 minutes | Same | E2 | **Informal estimate**, not a measured baseline |
| EV-05 | Quotation rules (R1 to R6) behave as specified | [Business rules](../02-business-analysis/business-rules.md) | E1 | T1 to T10; synthetic prices |
| EV-06 | The price guard rejects unsupported amounts | [AI layer](../04-solution-design/ai-layer.md) | E1 | T11, T12, T14. **In the demo, not in the production bot** |
| EV-07 | Phone and email are masked before model use | [AI layer](../04-solution-design/ai-layer.md) | E1 | T15. **Not applied to the Groq reply path** |
| EV-08 | Synthetic dashboard expectations: 5 Active, 4 Inactive, 1 No telemetry, 8 with usage | [Metric definitions](../05-data-and-analytics/metric-definitions.md) | E1 | Recomputed from `events.csv`; dashboard match is UAT-011 (E3) |
| EV-09 | Telemetry, offline library, voice and dashboard exist in v5.11.0 | [Baseline](../04-solution-design/version-5.11.0-baseline.md) | Author statement | Not evidenced publicly; to be validated |
| EV-10 | 12 UAT scenarios defined | [UAT cases](UAT-test-cases.md) | E3 | Not executed |
| EV-11 | Hypotheses H1 to H6 | [Problem statement](../01-project-discovery/problem-statement.md) | E4 | No data |
| EV-12 | Production source and internal data stay private | [Safety](../PORTFOLIO-SAFETY.md) | Policy | Git history (10 commits) scanned 2026-12-16 with no findings; repeat before each push |
| EV-13 | The SQL script runs without error in SQLite and reproduces the workbook's reports | [BA skills](../09-portfolio-showcase/BA-skills-demonstrated.md) | E1 | Executed 2026-12-16 in SQLite 3.53. Synthetic data; records T1 to T10 only; package list has three rows |

## Claims this portfolio does not make

- Any ROI, cost saving or revenue figure.
- That the tool alone caused a faster handling time.
- That reply quality or accuracy on real chats is measured.
- That any stakeholder approved any document.
- That the production bot has a price guard or full masking.
- That activity status shows an agent is working.

## Evidence files

| Item | Location |
|---|---|
| Test output | [automated-test-results.md](automated-test-results.md) |
| Excel workbook (rules and handling-time record) | `existing-demo/analysis/Orange_Reply_Dashboard.xlsx` |
| Visual evidence page | `assets/orange-reply-visual-proof.html` |
| SQL version of the quotation report | `existing-demo/sql/orange_quotation_report.sql` |
| Synthetic telemetry | `05-data-and-analytics/synthetic-data/` |
