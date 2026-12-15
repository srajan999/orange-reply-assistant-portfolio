# Non-functional requirements

Where a target has not been measured it is marked **Proposed target (requires validation)**. No performance figure here is a measured result.

| ID | Category | Requirement | Proposed target / measure | Status | Evidence / note |
|---|---|---|---|---|---|
| NFR-001 | Usability | The interface should support efficient use during customer interactions | Frequent actions reachable without leaving the chat; agent feedback in UAT | Proposed | UAT feedback not yet collected |
| NFR-002 | Performance | Common actions should respond within acceptable operational time limits | Proposed target (requires validation): rules-based quotation shown within 1 second; AI draft within a time agents judge workable, to be agreed | Proposed | Not measured |
| NFR-003 | Reliability | The solution should handle temporary AI or connectivity failures gracefully | Failure message shown; offline library still usable (BR-006) | Baseline claim | UAT-006 planned |
| NFR-004 | Security | Sensitive credentials must not be exposed in public documentation or repositories | Zero secrets in files or history | Demonstrated in part | T13 (key refused if missing; never in request body); Git history scanned 2026-12-16 with no findings ([safety](../PORTFOLIO-SAFETY.md)) |
| NFR-005 | Privacy | Customer-identifiable information must not be included in public portfolio assets | Zero customer data in public assets | Demonstrated in part | All data synthetic; T15 masks phone and email; UAT-012 pending |
| NFR-006 | Maintainability | Reference content and business rules should be documented clearly | Every rule has a rationale and a test | Demonstrated | [Business rules](business-rules.md) R1 to R8 with T1 to T15 |
| NFR-007 | Compatibility | Supported browser and environment requirements should be documented | A list of supported browsers and voice capability | Proposed | Not yet documented; see [integration overview](../04-solution-design/integration-overview.md) |
| NFR-008 | Data integrity | Quotation calculations must follow defined pricing rules | 100% of scenario tests pass | Demonstrated | 15 of 15 pass on synthetic data |
| NFR-009 | Auditability | Analytics events should have clear definitions and intended interpretations | Every event in the taxonomy has a meaning, trigger and required fields | Proposed | [Event taxonomy](../05-data-and-analytics/event-taxonomy.md) |
| NFR-010 | AI governance | Generated content must remain subject to appropriate human review | The agent sends every message; no auto-send | Baseline claim | R8 |

Open items: the price guard and Groq-path masking are demonstrated here but not in the production bot, so NFR-005 and NFR-010 carry residual risk (see [risk register](../07-project-governance/risk-register.md)).
