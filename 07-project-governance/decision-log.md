# Decision log

Only real decisions are recorded as decided. Decisions that belong to someone who has not been engaged are shown as **open**. **No decision here was made by a client, process owner or compliance stakeholder.**

## Decided (by the project creator)

| ID | Date | Decision | Reason | Effect |
|---|---|---|---|---|
| D-001 | 2026-12-16 | Rebuild the repository into the nine-section structure of the Portfolio Rebuild Master Blueprint | Make the portfolio read as one coherent dossier | Folders `01` to `09` |
| D-002 | 2026-12-16 | Keep `src`, `tests`, `data`, `sql` and `analysis` inside `existing-demo/` and keep all 15 tests | Preserve verified work; make clear the demo is not production | Moves only; no code changed |
| D-003 | 2026-12-16 | Label every requirement Demonstrated, Baseline claim or Proposed | Stop the portfolio overstating evidence | Status columns throughout |
| D-004 | 2026-12-16 | Present the 10-minute vs 20-minute handling figure with its limits, never as a controlled result | Honesty; risk R-006 and R-013 | [Limitations](../08-business-outcomes/limitations.md) |
| D-005 | 2026-12-16 | Use a synthetic telemetry dataset with expected results worked out in advance | No real telemetry is public | [Synthetic data](../05-data-and-analytics/synthetic-data/README.md) |
| D-006 | 2026-12-16 | Treat exactly 60 minutes as Active, following "within the previous 60 minutes" | Blueprint wording | Flagged as open item A-6 |
| D-007 | 2026-12-16 | Add BR-009 and BR-010 traceability rows and US-006 so every business requirement is traced | Complete RTM | [RTM](../02-business-analysis/requirements-traceability-matrix.md) |
| D-008 | 2026-12-16 | Publish no screenshots | None approved and redacted | [Screenshots](../assets/redacted-screenshots/README.md) |

## Open (need a business owner)

| ID | Decision needed | Owner | Linked item |
|---|---|---|---|
| O-001 | Should roll-up (R1) apply only when the bigger test is cheaper? | Process owner | CR-003, R-012 |
| O-002 | Is the package-comparison threshold correct as set? | Process owner | R4, A-2 |
| O-003 | Is 60 minutes the activity threshold, and is exactly 60 Active? | Process owner | CR-004, A-6 |
| O-004 | Apply masking to the Groq reply path? | Process owner / compliance | CR-002, R-011 |
| O-005 | Add a numeric price guard to production? | Process owner | CR-001, R-002 |

## Approvals

| Document | Approved by | Date |
|---|---|---|
| None | None | None |
