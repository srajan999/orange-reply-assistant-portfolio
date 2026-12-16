# Dashboard requirements

## 1. Purpose and audience

| Item | Content |
|---|---|
| Purpose | Show aggregated adoption, activity and feature use of the assistant, with definitions and limits visible |
| Target audience | Operations management and team leaders |
| Not for | Judging an individual agent's productivity or presence |

## 2. Reporting questions

See [analytics strategy](analytics-strategy.md#3-reporting-questions) (Q1 to Q6).

## 3. Requirements

| ID | Requirement | Links to |
|---|---|---|
| DB-01 | Show the headline tiles: registered agents, agents with recorded usage, active, inactive, no telemetry | FR-020, FR-022 |
| DB-02 | Show feature adoption rate and event counts per feature | FR-020 |
| DB-03 | Show usage trend over time for a chosen period | FR-020 |
| DB-04 | Show each agent's last recorded telemetry and status | FR-021, FR-022 |
| DB-05 | Label status as telemetry-based and show the 60-minute rule | FR-023 |
| DB-06 | Show **No telemetry** separately from **Inactive** | FR-023 |
| DB-07 | Provide a definition for every figure (tooltip or panel) | BR-008, NFR-009 |
| DB-08 | Show telemetry coverage and data-quality notes | NFR-009 |
| DB-09 | Contain no customer content | NFR-005 |

## 4. Filters and reporting dimensions

| Filter | Values |
|---|---|
| Period | Today, last 7 days, last 30 days, custom |
| Feature | AI assistance, voice dictation, offline library, quotation, package suggestion |
| Agent | Pseudonymous `agent_id` list |
| Status | Active, Inactive, No telemetry |
| Environment | As approved (synthetic in this repository) |

## 5. Refresh assumptions (proposed)

Status is calculated against the time the dashboard is opened or refreshed. A refresh interval is a configuration choice to be set by the process owner; no refresh rate is claimed for v5.11.0.

## 6. Wireframe (synthetic example)

```
+----------------------------------------------------------------------------+
| Orange Reply Assistant: Adoption and activity     Period: 2026-01-15        |
| Reference time: 12:00 UTC          Status = telemetry-based (60-minute rule)|
+----------------------------------------------------------------------------+
| Registered | With usage | Active | Inactive | No telemetry | Coverage        |
|     10     |      8     |   5    |    4     |      1       |  96.7% records  |
+----------------------------------------------------------------------------+
| Feature adoption (eligible agents)        | Usage trend                    |
| AI assistance      ████████░░  40%        |  (needs several periods)       |
| Offline library    ████████░░  40%        |                                |
| Voice dictation    ██████░░░░  30%        |                                |
| Quotation          ██████░░░░  30%        |                                |
| Package suggestion ████░░░░░░  20%        |                                |
+----------------------------------------------------------------------------+
| Agent    Last telemetry   Minutes   Status                                  |
| AG-010   11:55            5         Active                                  |
| AG-006   11:52            8         Active                                  |
| AG-001   11:30            30        Active                                  |
| AG-002   11:01            59        Active                                  |
| AG-004   11:00            60        Active (boundary)                       |
| AG-003   10:59            61        Inactive                                |
| AG-005   10:40            80        Inactive                                |
| AG-009   09:30            150       Inactive  (11:50 event rejected)        |
| AG-008   14 Jan 14:20     1,300     Inactive                                |
| AG-007   none             n/a       No telemetry                            |
+----------------------------------------------------------------------------+
| Note: status shows telemetry received, not whether an agent is working.     |
+----------------------------------------------------------------------------+
```

A copy of this wireframe is kept in [assets/dashboard-mockups](../assets/dashboard-mockups/README.md).

### Built example (synthetic data)

![Synthetic analytics dashboard](../assets/dashboard-mockups/dashboard-light.png)

[Interactive HTML](../assets/dashboard-mockups/orange-reply-analytics-dashboard.html). It implements the requirements above against the synthetic dataset only. Its reference-time slider shows AG-003 moving from Active (59 and 60 minutes) to Inactive (61 minutes).

## 7. Known limitations

Activity status depends on events arriving. Network failures, closed browsers, missed events and device interruptions affect it. It is not proof that an agent is working or idle ([metric definitions](metric-definitions.md#important-analytical-limitation)).

## 8. Validation

UAT-007 (event captured), UAT-008 to UAT-010 (status rules) and UAT-011 (dashboard matches synthetic source) are planned in the [UAT plan](../06-testing-and-validation/UAT-plan.md). Expected values for UAT-011 are the figures above.
