# Data flow

## 1. Reply and quotation flow

```mermaid
flowchart LR
    Msg[Customer message] --> Rules{Rules engine can answer?}
    Rules -- yes --> Facts[Facts: tests, prices, package option, booking step]
    Rules -- no --> Mask[Mask phone and email]
    Mask --> LLM[Language model drafts wording]
    Facts --> LLM
    Prices[(Approved prices)] --> Rules
    Prices --> LLM
    LLM --> Guard{Price guard: every amount from the rules?}
    Guard -- no --> Reject[Draft rejected]
    Guard -- yes --> Draft[Draft shown to agent]
    Facts --> Draft
    Draft --> Agent([Agent edits and sends])
```

![Data flow from customer message to aggregated dashboard](../assets/diagrams/data-flow.png)

Source: [data-flow.mmd](../diagrams/data-flow.mmd). Image: [PNG](../assets/diagrams/data-flow.png), [SVG](../assets/diagrams/data-flow.svg).

| Data item | Origin | Destination | Controls |
|---|---|---|---|
| Customer message | Chat tool | Rules engine; model if rules cannot answer | Masking before model use (partly) |
| Prices and packages | Approved source | Rules engine; prompt | Approved source only |
| Chat facts (city, tests, stage) | Conversation | Per-chat store | 24-hour window (FR-025) |
| Draft | Language model | Agent | Guard; agent review |
| Final reply | Agent | Customer | Agent sends |

## 2. Analytics data flow

```mermaid
flowchart LR
    Use[Agent uses a feature] --> Emit[Telemetry event emitted]
    Emit --> Valid{Matches event taxonomy?}
    Valid -- no --> Quarantine[Flag for data quality]
    Valid -- yes --> Store[(Telemetry store)]
    Store --> Calc[Metric calculation: active, adoption, feature use]
    Calc --> Dash[Dashboard]
    Dash --> Mgr([Operations management])
```

| Stage | Rule |
|---|---|
| Emit | Only events defined in the [event taxonomy](../05-data-and-analytics/event-taxonomy.md) |
| Store | Pseudonymous agent ID; no customer content |
| Calculate | Definitions in [metric definitions](../05-data-and-analytics/metric-definitions.md) |
| Show | Aggregated; observed telemetry kept distinct from inferred activity (FR-023) |

Missed events from network failure, closed browsers or device interruptions are a known limitation of the activity measure (see [limitations](../08-business-outcomes/limitations.md)).
