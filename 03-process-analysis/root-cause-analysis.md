# Root cause analysis (fishbone)

**Problem:** agents spend avoidable effort finding information and preparing consistent responses, and management cannot see tool adoption.

| Category | Contributing causes | Addressed by |
|---|---|---|
| **People** | Different levels of agent experience. Differences in familiarity with operational guidelines. Training and knowledge-retention challenges | Offline library, guided steps, adoption analytics for training (BR-001, BR-006, BR-009) |
| **Process** | Repetitive information retrieval. Multiple steps to prepare a response. Manual handling of structured information | Assisted drafting, rule-based quotation (BR-002, BR-003) |
| **Technology** | Workflow fragmentation. Limited consolidation of assistance capabilities. Limited visibility into usage patterns | Consolidated assistant, telemetry (BR-001, BR-007) |
| **Information** | Reference information distributed across resources. Need for consistent, approved information. Risk of outdated or incomplete reference material | Approved price and package sources, price guard (BR-003, BR-004, BR-010) |
| **Measurement** | Incomplete visibility into adoption. No standardised feature-usage indicators. Activity metrics not clearly defined | KPI framework and metric definitions (BR-007 to BR-009) |

```mermaid
flowchart LR
    P[People] --> X((Avoidable effort and inconsistency, no adoption view))
    Q[Process] --> X
    T[Technology] --> X
    I[Information] --> X
    M[Measurement] --> X
```

## A worked example in the Information category

| Question | Answer |
|---|---|
| What assumption was in the pricing logic? | Every package contains a CBC-type test |
| How was it checked? | The package list was recounted |
| What was found? | 11 of 38 packages had no CBC-type test (an earlier figure of 17 was wrong) |
| What changed? | The coverage rule was made explicit and tested (R3, T5) |
| What does it teach? | Reference data can be wrong in ways a rule depends on; check assumptions against the data, and re-check when the data changes |

Counts are from the internal package list; package names are not shared.

The causes are hypotheses informed by firsthand exposure, not findings of a formal study.
