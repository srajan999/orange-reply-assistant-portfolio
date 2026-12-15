# Version 5.11.0 baseline

**Orange Reply Assistant v5.11.0 is the final, frozen product baseline.** This portfolio rebuild documents it and changes nothing in it.

| Item | Position |
|---|---|
| Product version | v5.11.0, final |
| Changes to the product in this project | None. Out of scope |
| Changes to the existing dashboard | None. Out of scope |
| New features or integrations | None. Won't Have in this baseline |
| Production source code | Private. Not published |
| Public demo | `existing-demo/`: synthetic quotation rules and reply guard; **not** the production product |

## How to read capability claims

| Label | What it means for v5.11.0 |
|---|---|
| Demonstrated | Behaviour is shown by the public demo and its tests. It illustrates the rules; it does not prove they run identically in production |
| Baseline claim | The author states v5.11.0 does this. It is not evidenced in this public repository and should be validated against the product before being called implemented |
| Proposed | A requirement or measure defined in this portfolio, to be validated |

## Validation still needed against the baseline

| Item | What to verify |
|---|---|
| Telemetry events | The actual event names and fields against the [event taxonomy](../05-data-and-analytics/event-taxonomy.md) |
| Activity rule | That 60 minutes is the rule the dashboard applies, and whether exactly 60 minutes is Active |
| Dashboard figures | That counts reconcile to source events |
| Voice and offline features | Behaviour against UAT-005 and UAT-006 |
| Production guardrails | Whether the price guard and Groq-path masking exist in v5.11.0 (the author states they do not) |

## Frozen-baseline rule

Because v5.11.0 is frozen, any change a gap suggests becomes a change request ([change control](../07-project-governance/change-control.md)). The portfolio records the gap; it does not alter the product.
