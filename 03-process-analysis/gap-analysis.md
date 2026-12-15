# Gap analysis

| # | Area | AS-IS | TO-BE | Gap | Closed by | Status |
|---|---|---|---|---|---|---|
| G1 | Information access | Searched by hand across several references | Consolidated, approved sources and an offline library | No single place for approved information | BR-001, BR-006 / FR-004, FR-017, FR-018 | Baseline claim |
| G2 | Reply preparation | Constructed manually every time | Prepared with assistance, edited and sent by the agent | Repetitive drafting | BR-002 / FR-001 to FR-006 | Baseline claim |
| G3 | Quotation | Calculated by hand; old prices sometimes used | Rule-based from configured prices; missing price reported | No consistent calculation; risk of outdated figures | BR-003 / FR-007 to FR-010, FR-026, FR-027 | Demonstrated (synthetic) |
| G4 | Package decision | Compared by hand, often inconsistently | Comparison above threshold; cheaper option only | No consistent comparison rule | BR-004 / FR-011, FR-028 | Demonstrated (synthetic) |
| G5 | Parallel chats | Facts held in the agent's head | Facts stored per chat | Context switching and error risk | BR-001 / FR-024, FR-025 | Baseline claim |
| G6 | Voice | Everything typed | Dictation with review where supported | No dictation option | BR-005 / FR-014 to FR-016 | Baseline claim |
| G7 | Governance of AI content | No controls | Human review; unsupported prices rejected; masking | No defined controls | BR-010 / FR-005, FR-030 | Demonstrated in part |
| G8 | Visibility of tool use | None | Telemetry and dashboard | No view of adoption | BR-007, BR-009 / FR-019, FR-020 | Baseline claim |
| G9 | Meaning of activity | Not defined | 60-minute rule with stated limits | No agreed definition | BR-008 / FR-021 to FR-023 | Proposed |
| G10 | Evidence of benefit | Informal estimate of about 20 min | Controlled, defined measurement | Baseline was never measured | [Measurement methodology](../08-business-outcomes/measurement-methodology.md) | Open |

## Residual gaps after v5.11.0 (stated openly)

| Gap | Detail |
|---|---|
| Price guard | Not in the production bot; shown in the demo |
| Masking on the Groq reply path | Transcript is sent unmasked on that path |
| Reply quality | Not measured on real chats |
| Telemetry rule | The 60-minute threshold is to be confirmed against v5.11.0 rules |
| Roll-up rule | Can raise the price of small baskets; business decision pending |

These feed the [risk register](../07-project-governance/risk-register.md). Because v5.11.0 is frozen, any fix is a change request under [change control](../07-project-governance/change-control.md).
