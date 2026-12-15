# Capability model

| # | Capability | Business purpose | Requirements | Evidence status |
|---|---|---|---|---|
| 1 | Agent interaction layer | One place to work from during a chat; per-chat facts kept separate | BR-001; FR-024, FR-025, FR-029 | Baseline claim |
| 2 | AI-assisted response preparation | Reduce repetitive drafting; keep the agent in control | BR-002, BR-010; FR-001 to FR-006 | Baseline claim; guard demonstrated in the demo |
| 3 | Structured quotation assistance | Consistent totals from approved prices | BR-003; FR-007 to FR-010, FR-026, FR-027 | Demonstrated (synthetic) |
| 4 | Package guidance | Make package options easy to compare | BR-004; FR-011 to FR-013, FR-028 | Demonstrated (synthetic) |
| 5 | Voice interaction | Reduce manual typing where suitable | BR-005; FR-014 to FR-016 | Baseline claim |
| 6 | Offline articulation library | Approved wording without a live AI request | BR-006; FR-017, FR-018 | Baseline claim |
| 7 | Usage telemetry | Record defined events with defined meaning | BR-007, BR-008; FR-019, FR-021 | Baseline claim; rules proposed |
| 8 | Analytics and reporting | Adoption and feature use for management | BR-007, BR-009; FR-020, FR-022, FR-023 | Baseline claim; definitions proposed |

```mermaid
flowchart TB
    subgraph Agent_facing[Agent-facing]
        C1[1 Agent interaction layer]
        C2[2 AI response preparation]
        C3[3 Quotation assistance]
        C4[4 Package guidance]
        C5[5 Voice interaction]
        C6[6 Offline library]
    end
    subgraph Management_facing[Management-facing]
        C7[7 Usage telemetry]
        C8[8 Analytics and reporting]
    end
    C1 --> C2
    C1 --> C3
    C3 --> C4
    C1 --> C5
    C1 --> C6
    C2 --> C7
    C3 --> C7
    C4 --> C7
    C5 --> C7
    C6 --> C7
    C7 --> C8
```

## Cross-cutting controls

Human review (R8), approved references only, price guard (R7), masking (FR-030), key handling (NFR-004). See [risk register](../07-project-governance/risk-register.md).
