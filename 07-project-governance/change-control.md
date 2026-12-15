# Change control

This matters because **v5.11.0 is frozen**. A change request is how any wish to alter scope, the product or published content is recorded and decided.

## 1. Process

```mermaid
flowchart LR
    A[Change proposed] --> B[Log request with ID]
    B --> C[Assess scope and risk impact]
    C --> D[Set priority]
    D --> E{Decision by owner}
    E -- Approved --> F[Plan and update RTM, docs, risk register]
    E -- Rejected or deferred --> G[Record reason]
    F --> H[Record final decision in decision log]
    G --> H
```

## 2. Change request fields

| Field | Content |
|---|---|
| Change request ID | `CR-001` onward |
| Description | What is proposed |
| Business justification | Why |
| Scope impact | Which requirements, documents, folders |
| Risk impact | Which risks change |
| Priority | MoSCoW |
| Approval status | Proposed, approved, rejected, deferred |
| Final decision | The outcome and who decided |

## 3. Change log

| ID | Description | Justification | Scope impact | Risk impact | Priority | Approval status | Final decision |
|---|---|---|---|---|---|---|---|
| CR-001 | Add numeric price guard to the production reply path | Closes R-002 and I-1 | Product change; FR-005, NFR-010 | Lowers R-002 | Must Have | Proposed. No approval | Not decided; v5.11.0 stays frozen |
| CR-002 | Apply masking to the Groq reply path | Closes R-011 and I-2 | Product change; FR-030, NFR-005 | Lowers R-011 | Must Have | Proposed. No approval | Not decided; v5.11.0 stays frozen |
| CR-003 | Decide whether R1 (roll-up) applies only when the bigger test is cheaper | Closes R-012 | Business rule; FR-027 | Lowers R-012 | Must Have | Proposed. Needs process owner | Not decided |
| CR-004 | Confirm 60-minute activity rule and the exactly-60 boundary | Resolves A-6 | Metric definition; FR-021 | Lowers R-004 | Must Have | Proposed. Needs process owner | Not decided |
| CR-005 | Document supported browsers (NFR-007) | Closes I-5 | Documentation only | None | Should Have | Proposed | Not decided |

No row is approved, and none has been decided by a real stakeholder.

## 4. Rules

1. Changes to v5.11.0 are **Won't Have** in this baseline. A change request may be recorded, but it cannot alter the baseline in this project.
2. Documentation changes that do not touch the baseline may proceed, with the RTM and changelog updated.
3. Every change keeps IDs stable; an ID is never reused.
4. Approvals are recorded only when they happened.
