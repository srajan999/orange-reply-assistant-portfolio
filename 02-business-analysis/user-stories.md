# User stories

Written from the perspective of the people who use or oversee the solution. Measurable acceptance criteria are in [acceptance criteria](acceptance-criteria.md).

| Epic | ID | Story | Business requirement | Priority |
|---|---|---|---|---|
| 1 AI-assisted responses | US-001 | As a support agent, I want assistance preparing a customer-friendly response so that I can reduce repetitive manual drafting | BR-001, BR-002, BR-006 | Must Have |
| 2 Quotations | US-002 | As a support agent, I want a structured quotation workflow so that I can prepare customer quotations consistently | BR-003 | Must Have |
| 3 Package guidance | US-003 | As a support agent, I want guided package suggestions so that I can identify relevant configured options during a customer interaction | BR-004 | Must Have |
| 4 Voice assistance | US-004 | As a support agent, I want to dictate information so that I can reduce manual typing where appropriate | BR-005 | Should Have |
| 5 Management analytics | US-005 | As an operations manager, I want to understand extension adoption so that I can identify usage patterns and training opportunities | BR-007, BR-008, BR-009 | Must Have |
| 6 Governance | US-006 | As a compliance reviewer, I want AI-generated content and customer data to be controlled so that customers are protected and a person stays accountable | BR-010 | Must Have |

US-001 to US-005 come from the blueprint. US-006 is an addition so that BR-010 has a story of its own.

## Epic map

```mermaid
flowchart TD
    E1[Epic 1: AI-assisted responses] --> US1[US-001]
    E2[Epic 2: Quotations] --> US2[US-002]
    E3[Epic 3: Package guidance] --> US3[US-003]
    E4[Epic 4: Voice assistance] --> US4[US-004]
    E5[Epic 5: Management analytics] --> US5[US-005]
    E6[Epic 6: Governance] --> US6[US-006]
```
