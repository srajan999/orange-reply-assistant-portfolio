# Data-quality framework

Telemetry is only useful if its limits are known. These checks apply to the synthetic dataset now and would apply to real telemetry in a rollout. Related risks: R-004 and R-005.

## 1. Checks

| ID | Check | Rule | Synthetic result |
|---|---|---|---|
| DQ-01 | Completeness | All required fields present on every record | 30 of 30 pass |
| DQ-02 | Uniqueness | `event_id` unique | 30 unique |
| DQ-03 | Valid event type | `event_type` is in the taxonomy | 30 of 30 pass |
| DQ-04 | Valid feature | `feature_name` is in the allowed list and matches the event type | 30 of 30 pass |
| DQ-05 | Valid status | `event_status` is `recorded` or `rejected` | 29 recorded, 1 rejected (E-0025) |
| DQ-06 | Timestamp validity | ISO 8601 UTC; not in the future relative to the reference time | 30 of 30 pass |
| DQ-07 | Session start present | Every session ID has a `session_start` | All 9 sessions with events pass |
| DQ-08 | Session end optional | A missing `session_end` is expected, not an error | 8 sessions have no end (normal) |
| DQ-09 | Agent registered | `agent_id` appears in the agent table | 10 of 10 pass |
| DQ-10 | Reporting coverage | Registered agents with at least one qualifying event vs registered agents | 9 of 10 (90%); AG-007 reports nothing |
| DQ-11 | Reconciliation | Dashboard counts equal counts recomputed from source events | Basis for UAT-011 |

## 2. Telemetry coverage

Coverage is **qualifying records received and processed divided by expected records**, where the expected population and collection method are defined. In the synthetic case:

- Expected: 30 records generated for the test.
- Qualifying: 29. One record was rejected (E-0025) and is excluded from activity.
- Coverage: 29/30 = 96.7%. Agent-level reporting coverage: 9/10 = 90%.

For a real deployment the expected population would need a stated source (for example, registered agents times working hours) before coverage could be reported.

## 3. Known causes of missing or distorted telemetry

| Cause | Effect on reports |
|---|---|
| Network failure | Events not received; agent may appear Inactive |
| Browser closed or crashed | Missing `session_end`; last event may be old |
| Missed or duplicated events | Counts off; duplicates caught by DQ-02 |
| Device interruption or sleep | Gaps in activity |
| Agent working without using the assistant | Looks Inactive; this is not evidence of inactivity at work |

## 4. Handling

Failed checks are logged and shown as a data-quality note beside the affected figure. A figure with a known issue is labelled, not hidden. Repeated failures are raised as an issue in the [RAID log](../07-project-governance/RAID-log.md).
