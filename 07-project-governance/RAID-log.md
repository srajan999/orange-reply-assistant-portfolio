# RAID log

Risks, Assumptions, Issues and Dependencies, kept as separate sections so each can be managed on its own.

## Risks

Full register: [risk-register.md](risk-register.md) (R-001 to R-013).

## Assumptions

| ID | Assumption | Verified? |
|---|---|---|
| A-1 | Prices and package contents are current in the source the system reads | No |
| A-2 | The package-comparison threshold is a business setting | No |
| A-3 | Agents make the final decision and send the reply | Stated by the author |
| A-4 | Voice depends on browser and device | No |
| A-5 | Telemetry arrives reliably enough to show activity | No |
| A-6 | 60 minutes is the agreed telemetry recency threshold | No |

Details: [assumptions and constraints](../01-project-discovery/assumptions-and-constraints.md).

## Issues (things that are already true)

| ID | Issue | Effect | Action | Status |
|---|---|---|---|---|
| I-1 | The production bot has no numeric price guard on drafted replies | A drafted price could be wrong if the model ignores instructions | Demonstrated in the demo; fix would be a change request | Open |
| I-2 | The Groq reply path sends the transcript unmasked | Customer phone or email could reach that model | Change request to apply masking | Open |
| I-3 | The handling-time baseline of about 20 minutes was never measured | Improvement cannot be proven | Measurement plan in [methodology](../08-business-outcomes/measurement-methodology.md) | Open |
| I-4 | Reply quality on real chats is unmeasured | Consistency claim unsupported | Quality rubric proposed | Open |
| I-5 | Supported browsers are not documented | NFR-007 unmet | Document the list | Open |
| I-6 | An earlier internal count of 17 CBC-less packages was wrong; correct count is 11 of 38 | Corrected in all documents | Closed | Closed |
| I-7 | Git history had not been scanned for secrets in this rebuild | R-001 | Scanned 2026-12-16: 10 commits, no secrets or private endpoints. Repeat before each publication | Closed |

## Dependencies

See the external dependency register in the [integration overview](../04-solution-design/integration-overview.md#1-external-dependency-register) (D-1 to D-6).

| Documentation dependency | Needed for |
|---|---|
| Real v5.11.0 event names | Validate the event taxonomy |
| Confirmed activity threshold | FR-021, UAT-008 to UAT-010 |
| Process-owner decisions on R1 and the threshold | Final business rules |
| Approved, redacted screenshots | Any public screenshot, UAT-012 |
