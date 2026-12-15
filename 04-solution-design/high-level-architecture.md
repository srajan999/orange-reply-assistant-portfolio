# High-level architecture

This is documented at an **approved level of abstraction**. It does not expose credentials, private endpoints, authentication headers, production secrets or proprietary implementation details.

## 1. System context

```mermaid
flowchart LR
    Agent([Support agent]) --> Assistant[Orange Reply Assistant v5.11.0]
    Assistant --> ChatTool[Agent chat tool]
    Assistant --> RefData[(Approved prices and packages)]
    Assistant --> AI[External language models]
    Assistant --> Telemetry[Usage telemetry]
    Telemetry --> Dashboard[Management dashboard]
    Manager([Operations management]) --> Dashboard
    Owner([Process owner]) -. approves rules and data .-> RefData
```

## 2. High-level components

```mermaid
flowchart TB
    UI[Agent interaction layer in the chat tool] --> Rules[Rules engine: quotation, packages, booking step]
    UI --> Draft[AI drafting layer]
    UI --> Voice[Voice input]
    UI --> Lib[Offline articulation library]
    Rules --> Ref[(Approved reference data)]
    Draft --> Rules
    Draft --> Guard[Price guard and masking]
    UI --> Tel[Telemetry emitter]
    Tel --> Store[(Telemetry store)]
    Store --> BI[Analytics and dashboard]
```

| Component | Responsibility | Status |
|---|---|---|
| Agent interaction layer | Show facts, drafts and the next step; keep chats separate | Baseline claim |
| Rules engine | Decide tests, prices, package option, booking step | Demonstrated (synthetic) |
| AI drafting layer | Write wording from the rules' facts | Baseline claim |
| Price guard and masking | Reject unsupported prices; mask phone and email | Demonstrated in the demo only |
| Voice input | Dictation using browser capability | Baseline claim |
| Offline articulation library | Stored wording usable without live AI | Baseline claim |
| Telemetry emitter and store | Record defined events | Baseline claim |
| Analytics and dashboard | Aggregated reporting | Baseline claim |

## 3. User interaction

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Agent
    participant S as Assistant
    C->>A: Message
    A->>S: Ask for help
    S->>S: Rules check what they can answer
    S-->>A: Facts, quote or draft (reviewable)
    A->>A: Review and edit
    A->>C: Send final reply
    S-->>S: Record usage event
```

## 4. Security and privacy considerations

| Concern | Control | Status |
|---|---|---|
| Keys in code or Git | Keys read from local configuration or the options page, never source | Production claim; T13 in the demo |
| Customer data to models | Phone and email masked | Applied to suggestion and rewrite calls; **not to the Groq reply path** |
| Invented prices | Prices only from the list; numeric guard | Prompt in production; guard in the demo only |
| Auto-send | Assistant never sends | Production claim |
| Telemetry identity | Pseudonymous agent identifier | Proposed ([data dictionary](../05-data-and-analytics/data-dictionary.md)) |
| Public exposure | Synthetic data; no source, endpoints or secrets | [Safety statement](../PORTFOLIO-SAFETY.md) |

Dependencies and boundaries: [integration overview](integration-overview.md). Data movement: [data flow](data-flow.md).
