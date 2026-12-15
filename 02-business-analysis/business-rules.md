# Business rules

The rules below govern the quotation and AI-reply behaviour. Each is traced to requirements and tests in the table at the end. Prices in the examples are synthetic.

| # | Rule | Why | Trade-off |
|---|---|---|---|
| R1 | Two or more requested parts of one bigger test are quoted as the bigger test | Matches how the lab sells panels; avoids quoting many small tests | Can raise the price for small baskets. Example in [test results](../06-testing-and-validation/automated-test-results.md), case T10 |
| R2 | A bigger test already requested absorbs its parts | Avoids charging twice | None observed |
| R3 | A test is covered by a package that contains it, or by a listed alternative (CBC by CBC with ESR) | Makes the coverage explicit and testable | Alternatives must be reviewed when the package list changes |
| R4 | Package comparison applies only above the threshold | Keeps small quotes simple | The threshold value is a business decision |
| R5 | Show a package option only if it is cheaper than individual tests | A "saving" must be real | None observed |
| R6 | A missing price is reported as unavailable | Avoids quoting old or invented prices | Agent must check with a senior |
| R7 | The model may state only prices and report times the rules produced | Keeps the AI layer from inventing money figures | Requires the price guard (FR-005), which is in the portfolio demo, not yet in production |
| R8 | The agent sends every message; the assistant only inserts text | Keeps a person accountable for what the customer reads | Slower than auto-send |

## Decision for the business
Rule R1 applies at any price in the current design. The business should decide whether it should apply only when the bigger test is cheaper, or always. This is an **open decision owned by the process owner**, listed in the [BRD](business-requirements-document.md#3-open-decisions-owned-by-the-business) and the [decision log](../07-project-governance/decision-log.md).

## Traceability

| Rule | Requirements | Tests | Status |
|---|---|---|---|
| R1 | FR-027, BR-003 | T1, T10 | Demonstrated |
| R2 | FR-027, BR-003 | T3 | Demonstrated |
| R3 | FR-028, BR-004 | T5 | Demonstrated |
| R4 | FR-011, BR-004 | T7 | Demonstrated |
| R5 | FR-011, BR-004 | T6, T8 | Demonstrated |
| R6 | FR-009, BR-003 | T4, T9 | Demonstrated |
| R7 | FR-005, BR-010, NFR-010 | T11, T12, T14 | Demonstrated in the demo only; not in production |
| R8 | FR-003, FR-006, FR-010, FR-013, NFR-010 | none (design property of the production bot) | Baseline claim |
