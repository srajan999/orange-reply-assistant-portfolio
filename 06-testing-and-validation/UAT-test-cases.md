# UAT test cases

> **None of these 12 scenarios has been executed.** They are proposed. "Actual result", "Pass / fail" and "Evidence" stay blank until a test is run. Automated tests that already pass are in [automated test results](automated-test-results.md) and are a different thing.

Fields for every case: objective, preconditions, test data, execution steps, expected result, actual result, pass/fail status, evidence reference, defect ID.

Synthetic data referenced below is in [synthetic-data](../05-data-and-analytics/synthetic-data/); the reference time is 2026-01-15 12:00 UTC.

## Summary

| Test ID | Scenario | Requirement | Story | Status |
|---|---|---|---|---|
| UAT-001 | Prepare a customer response | BR-001, BR-002 | US-001 | Not executed |
| UAT-002 | Provide incomplete information | BR-002, BR-010 | US-001 | Not executed |
| UAT-003 | Prepare a quotation | BR-003 | US-002 | Not executed |
| UAT-004 | Request package guidance | BR-004 | US-003 | Not executed |
| UAT-005 | Use voice input | BR-005 | US-004 | Not executed |
| UAT-006 | Access offline articulation | BR-006 | US-001 | Not executed |
| UAT-007 | Record feature usage | BR-007, BR-009 | US-005 | Not executed |
| UAT-008 | Check activity at 59 minutes | BR-008 | US-005 | Not executed |
| UAT-009 | Check activity after 60 minutes | BR-008 | US-005 | Not executed |
| UAT-010 | Simulate missing telemetry | BR-008 | US-005 | Not executed |
| UAT-011 | Review synthetic dashboard | BR-009 | US-005 | Not executed |
| UAT-012 | Review public screenshots | BR-010 | US-006 | Not executed |

## UAT-001: Prepare a customer response
| Field | Content |
|---|---|
| Objective | Confirm a reviewable response is produced and the agent keeps control |
| Preconditions | Assistant installed; a customer message is open; AI service reachable |
| Test data | Synthetic message: "Can I get my thyroid test done at home?" |
| Steps | 1 Request a reply. 2 Read the draft. 3 Edit one sentence. 4 Send manually |
| Expected | A draft appears; nothing is sent until the agent sends; edits are kept |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-002: Provide incomplete information
| Field | Content |
|---|---|
| Objective | Missing information is requested, not invented |
| Preconditions | As UAT-001; no city given |
| Test data | Synthetic message: "How much is the full body check?" with no city |
| Steps | 1 Request a reply. 2 Read the draft |
| Expected | Draft asks for the missing city; states no price or fact it cannot support |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-003: Prepare a quotation
| Field | Content |
|---|---|
| Objective | Configured pricing rules are followed |
| Preconditions | Approved synthetic price list loaded |
| Test data | Sodium, Potassium, Vitamin D, Thyroid Profile |
| Steps | 1 Enter the tests. 2 Generate the quotation. 3 Compare with the expected |
| Expected | Kidney Function Panel Rs 800 + Vitamin D Rs 900 + Thyroid Profile Rs 800 = Rs 2,500; no invented price (automated T10 gives the same) |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-004: Request package guidance
| Field | Content |
|---|---|
| Objective | Configured guidance is presented, and only when cheaper |
| Preconditions | Synthetic packages loaded; basket above threshold |
| Test data | CBC, Vitamin D, Thyroid Profile (individual Rs 1,950) |
| Steps | 1 Generate the quotation. 2 Read the package suggestion |
| Expected | Package option Rs 1,700, saving Rs 250; presented as a package option, not medical advice (automated T6) |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-005: Use voice input
| Field | Content |
|---|---|
| Objective | Transcription is available for review and correction |
| Preconditions | Browser and microphone support voice; permission granted |
| Test data | Spoken sentence of about 15 words |
| Steps | 1 Start dictation. 2 Speak. 3 Review the transcript. 4 Correct one word. 5 Repeat with voice unavailable |
| Expected | Transcript shown before use; editable; if voice is unavailable a clear message appears and typing still works |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-006: Access offline articulation
| Field | Content |
|---|---|
| Objective | Stored content remains usable without a live AI request |
| Preconditions | Library populated; AI service disabled or network off |
| Test data | Any stored articulation |
| Steps | 1 Disable the AI connection. 2 Search the library. 3 Insert wording |
| Expected | Content found and inserted without an AI request |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-007: Record feature usage
| Field | Content |
|---|---|
| Objective | A defined telemetry event is captured |
| Preconditions | Telemetry enabled in a test environment |
| Test data | One use of each feature |
| Steps | 1 Use each feature once. 2 Query the telemetry store |
| Expected | One qualifying event per use with the required fields from the [data dictionary](../05-data-and-analytics/data-dictionary.md); no customer content |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-008: Check activity at 59 minutes
| Field | Content |
|---|---|
| Objective | Status follows the active threshold |
| Preconditions | Synthetic dataset loaded; reference time 2026-01-15 12:00 UTC |
| Test data | AG-002, last qualifying event 11:01 |
| Steps | 1 Open the dashboard at the reference time. 2 Read AG-002's status |
| Expected | Active (59 minutes) |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-009: Check activity after 60 minutes
| Field | Content |
|---|---|
| Objective | Status follows the inactive threshold |
| Preconditions | As UAT-008 |
| Test data | AG-003, last qualifying event 10:59; also AG-004 at exactly 60 minutes |
| Steps | 1 Read AG-003's status. 2 Read AG-004's status |
| Expected | AG-003 Inactive (61 minutes). AG-004 Active (60 minutes) as the rule is written; confirm the boundary with the process owner (A-6) |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-010: Simulate missing telemetry
| Field | Content |
|---|---|
| Objective | Missing telemetry is represented correctly with its limitation |
| Preconditions | As UAT-008 |
| Test data | AG-007 (no events); AG-009 (later event rejected) |
| Steps | 1 Read AG-007's status. 2 Read AG-009's status. 3 Read the limitation note |
| Expected | AG-007 No telemetry, not "inactive at work". AG-009 Inactive (150 minutes), because the 11:50 event is not qualifying. Limitation visible |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-011: Review synthetic dashboard
| Field | Content |
|---|---|
| Objective | Counts match the synthetic source data |
| Preconditions | Synthetic data loaded into the dashboard |
| Test data | `agents.csv`, `events.csv` |
| Steps | 1 Open the dashboard. 2 Compare each tile with the expected results |
| Expected | Registered 10; with usage 8; Active 5; Inactive 4; No telemetry 1; feature events 18; adoption AI 40%, library 40%, voice 30%, quotation 30%, package 20% |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |

## UAT-012: Review public screenshots
| Field | Content |
|---|---|
| Objective | No sensitive information is exposed |
| Preconditions | Any screenshots proposed for publication |
| Test data | Each image, zoomed to full size |
| Steps | 1 Check for customer data, agent identities, internal prices, keys, client logos. 2 Record approval |
| Expected | No sensitive content. Currently no screenshots are published, so nothing is at risk |
| Actual / Pass-fail / Evidence / Defect | Not executed / n/a / n/a / n/a |
