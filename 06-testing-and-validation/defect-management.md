# Defect and feedback management

## 1. Defect log

| Defect ID | Test | Description | Severity | Status |
|---|---|---|---|---|
| none | n/a | No UAT has been executed, so no defect has been raised from UAT | n/a | n/a |

Known gaps already identified by the author are **not** defects found in UAT; they are recorded as risks and gaps ([gap analysis](../03-process-analysis/gap-analysis.md), [risk register](../07-project-governance/risk-register.md)).

## 2. Severity

| Severity | Meaning | Example |
|---|---|---|
| Critical | Wrong customer-facing price, or sensitive data exposed | A drafted price not on the list reaches the agent as if verified |
| High | Rule behaves against its definition | Roll-up applied when the business says not to |
| Medium | Status or count wrong in reporting | Agent shown Active at 61 minutes |
| Low | Wording, layout or minor usability | Unclear tooltip |

## 3. Workflow

```mermaid
flowchart LR
    A[Found in UAT or use] --> B[Log with ID, test, steps, expected, actual]
    B --> C[Triage severity]
    C --> D{Product change needed?}
    D -- yes --> E[Raise change request: v5.11.0 is frozen]
    D -- no --> F[Fix documentation or data]
    E --> G[Decision recorded]
    F --> H[Retest and close]
    G --> H
```

## 4. Defect record (template)

| Field | Content |
|---|---|
| ID | `DEF-001` onward |
| Test ID | For example UAT-009 |
| Requirement | For example BR-008 |
| Steps | Numbered |
| Expected | From the test case |
| Actual | What happened |
| Evidence | Link in the [evidence register](evidence-register.md) |
| Severity | See above |
| Owner | Named person |
| Status | Open, in review, change request raised, closed |

## 5. Feedback collection

| Source | Method | Goes to |
|---|---|---|
| Agents | Short note after UAT or in the tool | Team leader, then this log |
| Team leaders | Weekly review | Prioritisation |
| Operations management | Dashboard review | [Decision log](../07-project-governance/decision-log.md) |

Feedback that asks for new features is logged and treated under [change control](../07-project-governance/change-control.md); it is not applied to v5.11.0.
