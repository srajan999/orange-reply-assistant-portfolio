# Functional Requirements Specification (FRS)

The FRS translates the [business requirements](business-requirements-document.md) into specific system behaviours. Status labels: **Demonstrated**, **Baseline claim**, **Proposed** (see the [README](../README.md#14-status-labels-used-in-this-repository)). Test IDs (T1 to T15) are automated tests in [existing-demo](../existing-demo/); see [results](../06-testing-and-validation/automated-test-results.md).

## 1. AI-assisted response preparation (BR-002, BR-010)

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-001 | The solution shall accept a support query or relevant input from the agent | BR-002 | Baseline claim | Not evidenced here |
| FR-002 | The solution shall assist in preparing a structured, customer-friendly response | BR-002 | Baseline claim | Rules decide facts; a language model writes the wording ([AI layer](../04-solution-design/ai-layer.md)). Reply quality not measured |
| FR-003 | The agent shall be able to review the generated response before using it | BR-002 | Baseline claim | Assistant inserts text; it does not send (R8) |
| FR-004 | The solution shall support the use of approved reference information where configured | BR-001 | Baseline claim | Live price list and rules feed the prompt |
| FR-005 | The solution shall avoid presenting unsupported information as verified business facts | BR-002, BR-010 | Demonstrated in part | Price guard rejects unsupported amounts: T11, T12, T14. **Guard is in the demo, not the production bot** |
| FR-006 | The agent shall retain responsibility for reviewing and sending the final customer response | BR-002, BR-010 | Baseline claim | R8 |

## 2. Quotation assistance (BR-003)

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-007 | The solution shall support structured quotation preparation using configured reference data | BR-003 | Demonstrated | T1 to T10 |
| FR-008 | The quotation workflow shall calculate applicable totals using defined pricing rules | BR-003 | Demonstrated | T1, T6, T10; rules R1 to R5 |
| FR-009 | The solution shall not invent prices when an approved price is unavailable | BR-003 | Demonstrated | T4, T9; R6 |
| FR-010 | The output shall be reviewable before being used in a customer interaction | BR-003 | Baseline claim | R8 |

## 3. Package guidance (BR-004)

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-011 | The solution shall support package suggestions based on configured reference guidance. Comparison applies above the threshold, compares one- and two-package options with individual tests, and shows an option only if it is cheaper | BR-004 | Demonstrated | T6, T7, T8; R4, R5 |
| FR-012 | Package suggestions shall be distinguishable from confirmed medical or diagnostic advice | BR-004, BR-010 | Proposed | Earlier scope excluded medical advice; presentation not evidenced |
| FR-013 | The agent shall be able to review the suggestion before presenting it | BR-004 | Baseline claim | R8 |

## 4. Voice assistance (BR-005)

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-014 | The solution shall support voice-based input where the configured browser and device capabilities permit | BR-005 | Baseline claim | Depends on browser and device (A-4) |
| FR-015 | Transcribed input shall be available for review | BR-005 | Baseline claim | UAT-005 planned |
| FR-016 | Voice-assisted text shall be presented in a suitable customer-facing format | BR-005 | Baseline claim | UAT-005 planned |

## 5. Offline articulation library (BR-001, BR-006)

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-017 | The solution shall provide access to stored articulation content without requiring a live AI request | BR-006 | Baseline claim | UAT-006 planned |
| FR-018 | The agent shall be able to locate and reuse appropriate reference wording | BR-006 | Baseline claim | UAT-006 planned |

## 6. Operational analytics (BR-007, BR-008, BR-009)

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-019 | The analytics solution shall record defined extension usage events | BR-007 | Baseline claim | [Event taxonomy](../05-data-and-analytics/event-taxonomy.md); UAT-007 |
| FR-020 | The dashboard shall present agent and feature-usage information in an aggregated management-oriented format | BR-007, BR-009 | Baseline claim | [Dashboard requirements](../05-data-and-analytics/dashboard-requirements.md) |
| FR-021 | Activity status shall be calculated using the agreed telemetry recency threshold (60 minutes) | BR-008 | Proposed | UAT-008, UAT-009; threshold to confirm (A-6) |
| FR-022 | The dashboard shall distinguish active and inactive status according to documented metric definitions | BR-008 | Proposed | [Metric definitions](../05-data-and-analytics/metric-definitions.md) |
| FR-023 | Analytics reports shall clearly distinguish observed telemetry from inferred agent activity | BR-008, BR-010 | Proposed | UAT-010 |

## 7. Supplementary rule-level requirements (carried over from the earlier version)

Detail from the demonstrated quotation rules and the chat workflow. They refine the requirements above.

| ID | Requirement | BR | Status | Evidence / note |
|---|---|---|---|---|
| FR-024 | Store facts (city, tests, quote, stage) per chat so parallel chats stay separate | BR-001 | Baseline claim | Old FR1 |
| FR-025 | Consider only messages from the last 24 hours | BR-001 | Baseline claim | Old FR2 |
| FR-026 | Look up each test's price for the customer's city | BR-003 | Baseline claim | Demo uses a static synthetic list; production uses a live price service |
| FR-027 | Replace two or more requested parts with the bigger test that contains them; a bigger test already requested absorbs its parts; parts stay if the bigger test has no price | BR-003 | Demonstrated | T1 to T4, T10; R1, R2 |
| FR-028 | Treat a test as covered when a package contains it or a listed alternative (CBC is covered by CBC with ESR) | BR-004 | Demonstrated | T5; R3 |
| FR-029 | Determine the next booking step from the conversation | BR-002 | Baseline claim | Old FR8; see [AS-IS](../03-process-analysis/as-is-process.md) stages |
| FR-030 | Mask phone numbers and emails before any transcript is sent to a model | BR-010 | Demonstrated in part | T15. **Not applied to the Groq reply path**, which sends the raw transcript |

## 8. Migration from the earlier requirement IDs

| Earlier ID | Now |
|---|---|
| BR1 (facts separate per chat) | BR-001, FR-024 |
| BR2 (current prices per city) | BR-003, FR-026 |
| BR3 (package comparison) | BR-004, FR-011 |
| BR4 (no invented price) | BR-003, BR-010, FR-009 |
| BR5 (follow booking steps) | BR-002, FR-029 |
| FR1 / FR2 / FR3 | FR-024 / FR-025 / FR-026 |
| FR4 / FR5 / FR6 | FR-027 / FR-028 / FR-011 |
| FR7 | FR-009 |
| FR8 | FR-029 |
| FR9 / FR10 / FR11 | FR-002 / FR-005 / FR-030 |

## 9. Acceptance criteria

Measurable criteria for each story are in [acceptance criteria](acceptance-criteria.md).
