# TO-BE process (proposed future state)

This is the target workflow with the assistance solution. Whether each step is implemented in v5.11.0 is shown by the status labels in the [FRS](../02-business-analysis/functional-requirements.md).

## 1. Workflow

```mermaid
flowchart TD
    A[1 Receive customer query] --> B[2 Identify the request category]
    B --> C[3 Use the assistance solution for information or response preparation]
    C --> D[4 Review the generated or retrieved information]
    D --> E[5 Use quotation or package guidance where applicable]
    E --> F[6 Verify the output against approved business rules]
    F --> G[7 Edit where necessary]
    G --> H[8 Send the final response]
    H --> I[9 Capture usage telemetry]
    I --> J[10 Provide aggregated adoption and utilisation information to management]
```

![TO-BE workflow](../assets/diagrams/to-be-workflow.png)

Source diagram: [to-be-workflow.mmd](../diagrams/to-be-workflow.mmd).

## 2. What changes at each step

| TO-BE step | Change from AS-IS | Requirement |
|---|---|---|
| 2 | Request is categorised so the right help is offered | FR-029 |
| 3 | One place for approved information, drafting and the offline library | FR-002, FR-004, FR-017 |
| 4 | The agent reviews every generated or retrieved item | FR-003, FR-010 |
| 5 | Quotation from approved prices; cheaper package shown only if genuinely cheaper | FR-007 to FR-011 |
| 6 | Output checked against approved rules; unsupported prices rejected | FR-005, FR-009 |
| 7 | The agent edits freely | FR-003 |
| 8 | The agent sends. The assistant never sends | FR-006 |
| 9 | Defined usage events are recorded | FR-019 |
| 10 | Aggregated, definition-backed reporting for management | FR-020 to FR-023 |

## 3. Human accountability

The assistant prepares; the agent decides and sends. This is the central control for AI-assisted operations (BR-010, NFR-010).

## 4. What the assistant changes in the observed booking workflow

- It tracks the facts for each chat separately (FR-024).
- It shows the next booking step (FR-029).
- It prepares the quotation from current prices and marks a missing price as unavailable (FR-009).
- It shows the package comparison, leaving the decision and the reply to the agent (FR-011).

See also: [gap analysis](gap-analysis.md) and [process improvement](process-improvement.md).
