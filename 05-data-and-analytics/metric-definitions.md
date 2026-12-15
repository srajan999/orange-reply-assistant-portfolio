# Metric definitions

Every number on the dashboard has one definition. Worked values come from the **synthetic** dataset ([synthetic-data](synthetic-data/)) at the reference time **2026-01-15 12:00 UTC**, reporting period **2026-01-15 00:00 to 12:00 UTC**.

A **qualifying event** is one with `event_status = recorded` whose `event_type` is in the [event taxonomy](event-taxonomy.md). Events with another status (for example `rejected`) are not qualifying.

| Metric | Definition | Synthetic result |
|---|---|---|
| Registered agents | Number of agent accounts configured for the solution | 10 |
| Agents with recorded usage | Distinct agents with at least one qualifying event during the reporting period | 8 (AG-001 to AG-006, AG-009, AG-010) |
| Feature usage | Count of valid, defined feature events within the reporting period (session events excluded) | 18 |
| Active status | An agent or session is **Active** when qualifying telemetry was received within the previous 60 minutes | 5 agents, 5 sessions |
| Inactive status | An agent or session is **Inactive** when no qualifying telemetry was received for more than 60 minutes | 4 agents, 4 sessions |
| No telemetry | The agent has no qualifying event at all. Reported separately; **not** treated as inactive at work | 1 agent (AG-007) |
| Feature adoption rate | Eligible agents using a specified feature divided by all eligible agents, as a percentage | AI 40%, library 40%, voice 30%, quotation 30%, package 20% |
| Repeat usage | Agents with two or more feature events in the period | 5 agents |
| Telemetry coverage | Percentage of expected reporting records successfully received and processed, where the expected population and collection method are defined | 29 of 30 records qualifying (96.7%); 9 of 10 registered agents reporting (90%) |

## Boundary rule for status

"Within the previous 60 minutes" is calculated as: reference time minus the agent's latest qualifying event, **60 minutes or less = Active**, **more than 60 minutes = Inactive**. This follows the blueprint wording (Active within the previous 60 minutes, Inactive for more than 60). Whether exactly 60 minutes counts as Active is an open item to confirm against the v5.11.0 telemetry rules (A-6).

| Agent | Latest qualifying event | Minutes before reference | Status | Why it is in the dataset |
|---|---|---|---|---|
| AG-006 | 11:52 | 8 | Active | Normal case |
| AG-010 | 11:55 | 5 | Active | Normal case |
| AG-001 | 11:30 | 30 | Active | Normal case |
| AG-002 | 11:01 | **59** | Active | Boundary: just inside (UAT-008) |
| AG-004 | 11:00 | **60** | Active | Boundary: exactly on the line (open item A-6) |
| AG-003 | 10:59 | **61** | Inactive | Boundary: just outside (UAT-009) |
| AG-005 | 10:40 | 80 | Inactive | Session ended earlier |
| AG-009 | 09:30 | 150 | Inactive | A later event at 11:50 has status `rejected`, so it is not qualifying (data-quality case) |
| AG-008 | previous day 14:20 | 1,300 | Inactive | Outside the reporting period |
| AG-007 | none | n/a | No telemetry | Registered, never reported (UAT-010) |

## Important analytical limitation

Activity status is a **telemetry-based indicator**. It does **not** independently prove that an agent is continuously working, serving customers, or actively interacting with the extension. Network failures, browser closure, missed events and device interruptions can all change the status. Reports must show observed telemetry separately from anything inferred (FR-023).
