# Acceptance criteria

Each criterion is written to be checked with a yes or no. Prices and telemetry in examples are **synthetic**. Criteria describe the target behaviour; whether v5.11.0 meets them is to be shown in UAT ([UAT plan](../06-testing-and-validation/UAT-plan.md)).

## US-001: AI-assisted response

| # | Criterion | Check |
|---|---|---|
| AC-001-1 | Given an agent supplies a query, when a response is requested, then a draft appears in the reply area | Draft visible |
| AC-001-2 | Given a draft is shown, then nothing is sent until the agent sends it | Zero auto-sent messages |
| AC-001-3 | Given a draft states a price, then every price equals a price from the approved list | 0 unsupported amounts (demo: T11, T12) |
| AC-001-4 | Given the query lacks needed information (for example no city), then the draft asks for it and states no invented value | UAT-002 |
| AC-001-5 | Given no live AI connection, then stored articulations remain searchable and reusable | UAT-006 |

## US-002: Quotation

| # | Criterion | Check |
|---|---|---|
| AC-002-1 | The configured reference price is used for each test | T1 |
| AC-002-2 | The total equals the sum of the quoted lines under rules R1 to R5. Example: Vitamin D Rs 900 + Thyroid Profile Rs 800 + Kidney Function Panel Rs 800 = Rs 2,500 | T10 |
| AC-002-3 | A test with no price appears as unavailable, shows no price, and is excluded from the total | T9 |
| AC-002-4 | The agent can review the quotation before using it | UAT-003 |

## US-003: Package guidance

| # | Criterion | Check |
|---|---|---|
| AC-003-1 | Suggestions use configured package guidance only | UAT-004 |
| AC-003-2 | A package option is shown only if its total is lower than the individual total. Example: Rs 1,700 vs Rs 1,950, saving Rs 250 | T6, T8 |
| AC-003-3 | No comparison is shown at or below the threshold | T7 |
| AC-003-4 | The suggestion is presented as a package option, not as medical or diagnostic advice | UAT-004 (proposed) |
| AC-003-5 | The agent can review the suggestion before presenting it | UAT-004 |

## US-004: Voice assistance

| # | Criterion | Check |
|---|---|---|
| AC-004-1 | Voice input can be started where the browser and device allow | UAT-005 |
| AC-004-2 | The transcription is shown before it is used | UAT-005 |
| AC-004-3 | The agent can edit the transcription | UAT-005 |
| AC-004-4 | If voice is unavailable or fails, a clear message is shown and typing still works | UAT-005 |

## US-005: Management analytics

| # | Criterion | Check |
|---|---|---|
| AC-005-1 | Agent usage and feature usage can be reviewed in aggregate | UAT-007, UAT-011 |
| AC-005-2 | Active means qualifying telemetry within the previous 60 minutes. An agent whose last event was 59 minutes ago is **Active** | UAT-008 |
| AC-005-3 | An agent whose last qualifying event was 61 minutes ago is **Inactive** | UAT-009 |
| AC-005-4 | An agent with no qualifying telemetry is shown as **No telemetry**, not as inactive at work, with the limitation stated | UAT-010 |
| AC-005-5 | Every figure has a definition in the [metric definitions](../05-data-and-analytics/metric-definitions.md) | Review |
| AC-005-6 | On the synthetic dataset the dashboard shows 5 Active, 4 Inactive, 1 No telemetry, 8 agents with recorded usage, at the reference time 2026-01-15 12:00 UTC | UAT-011 |

## US-006: Governance

| # | Criterion | Check |
|---|---|---|
| AC-006-1 | The agent sends every customer message | UAT-001, R8 |
| AC-006-2 | Phone numbers and emails are masked before a transcript goes to a model | T15 (demo) |
| AC-006-3 | No credential appears in source, documents or Git history | Safety checklist 1 |
| AC-006-4 | Public screenshots contain no customer or internal data | UAT-012 |
