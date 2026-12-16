# AS-IS process (current state)

The agent's operational journey before the assistance layer.

## 1. Workflow

```mermaid
flowchart TD
    A[1 Receive customer query] --> B[2 Understand the requirement]
    B --> C[3 Identify the relevant business rule or information]
    C --> D[4 Search operational references]
    D --> E[5 Prepare the response manually]
    E --> F[6 Verify the information]
    F --> G[7 Complete quotation or package steps]
    G --> H[8 Review the response]
    H --> I[9 Send to the customer]
```

![AS-IS workflow](../assets/diagrams/as-is-workflow.png)

Source diagram: [as-is-workflow.mmd](../diagrams/as-is-workflow.mmd).

## 2. Friction points

| Step | Friction | Effect |
|---|---|---|
| 3 to 4 | Repeated reference searches; guidance spread across resources | Time lost; inconsistent answers |
| 5 | Manual response construction; the same greeting, booking and clarification messages typed many times a shift | Repetitive effort |
| 7 | Repetitive quotation preparation; agents searched price lists by hand and sometimes used old figures; package comparison done by hand, often inconsistently | Risk of wrong or inconsistent quotes |
| All | Context switching: agents held city, tests and quote for several customers in their heads | Errors and slower handling |
| All | Limited visibility into internal tool adoption | Management cannot see use or training needs |

These observations come from the author's firsthand exposure. They are not the result of a formal time-and-motion study.

## 3. Booking workflow stages (observed setting)

```mermaid
flowchart TD
    A[Customer enquiry arrives] --> B{"Pincode or city known?"}
    B -- No --> B1[Ask for pincode]
    B1 --> B
    B -- Yes --> C{"Serviceable in city?"}
    C -- No --> C1[Explain availability, offer alternatives]
    C -- Yes --> D[Collect requested tests]
    D --> E{"Individual total above threshold?"}
    E -- No --> F[Quote individual tests]
    E -- Yes --> G[Compare with packages]
    G --> H{"Cheaper package option?"}
    H -- Yes --> I[Quote package option and add-ons]
    H -- No --> F
    F --> J[Share quotation, confirm booking]
    I --> J
    J --> K[Booking confirmed]
```

Next: [TO-BE process](to-be-process.md).
