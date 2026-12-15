# Business Requirements Document (BRD)

Each requirement has a unique ID, description, business rationale, priority, primary stakeholder and validation method. Status labels: **Demonstrated** (synthetic demo and automated tests here), **Baseline claim** (described as part of v5.11.0, not evidenced in this public repo), **Proposed** (to be validated).

> These are proposed portfolio requirements. They must be validated against the actual v5.11.0 baseline before any is labelled implemented.

## 1. Business requirements

| ID | Business requirement | Business rationale | Priority | Primary stakeholder | Validation | Status |
|---|---|---|---|---|---|---|
| BR-001 | Consolidate access to commonly used customer-support information | Cuts repeated searching and context switching (OBJ-1) | Must Have | Agents | UAT-001 | Baseline claim |
| BR-002 | Support structured preparation of customer-facing responses | Faster, more consistent replies (OBJ-1, OBJ-2) | Must Have | Agents, team leaders | UAT-002 | Baseline claim |
| BR-003 | Provide guided quotation preparation | Consistent totals from approved prices; no invented prices (OBJ-2, OBJ-3) | Must Have | Agents, process owner | UAT-003 | Demonstrated (synthetic) |
| BR-004 | Support relevant package recommendation guidance | Real, consistent savings shown to customers (OBJ-2, OBJ-4) | Must Have | Agents, process owner | UAT-004 | Demonstrated (synthetic) |
| BR-005 | Provide voice-assisted input capabilities | Less manual typing where suitable (OBJ-1, OBJ-6) | Should Have | Agents | UAT-005 | Baseline claim |
| BR-006 | Maintain access to reference articulations without continuous AI connectivity | Work continues if AI is slow or unavailable (OBJ-5) | Must Have | Agents | UAT-006 | Baseline claim |
| BR-007 | Provide operational usage visibility | Management cannot manage what it cannot see (OBJ-7, OBJ-8) | Must Have | Operations management | UAT-007 | Baseline claim |
| BR-008 | Distinguish recently active and inactive usage sessions using defined telemetry rules | Activity figures need one documented meaning (OBJ-8) | Must Have | Operations management | UAT-008, UAT-009, UAT-010 | Proposed |
| BR-009 | Support management-level feature adoption analysis | Targets training and improvement (OBJ-7, OBJ-8) | Should Have | Team leaders, operations management | UAT-007, UAT-011 | Proposed |
| BR-010 | Establish governance controls for customer information and AI-generated content | Protects customers; keeps a person accountable (OBJ-9) | Must Have | Compliance / security, process owner | UAT-002, UAT-012 | Demonstrated in part |

## 2. MoSCoW prioritisation

| Priority | Scope |
|---|---|
| **Must Have** | BR-001, BR-002, BR-003, BR-004, BR-006, BR-007, BR-008, BR-010: core response assistance, quotation assistance, approved reference handling, essential usage analytics, privacy and security controls |
| **Should Have** | BR-005, BR-009: voice assistance, feature-level adoption analysis, advanced reporting |
| **Could Have** | Additional analytical views, expanded reporting dimensions, optional presentation enhancements |
| **Won't Have (this baseline)** | New product features, production source-code publication, new integrations, changes to v5.11.0 |

Full prioritisation and change rules: [prioritisation](../07-project-governance/prioritisation.md) and [change control](../07-project-governance/change-control.md).

## 3. Open decisions owned by the business

| Decision | Options | Why it matters |
|---|---|---|
| Should the roll-up rule (parts replaced by a bigger test) apply at any price, or only when the bigger test is cheaper? | Always / only when cheaper | A rolled-up quote can cost more than the separate tests (R1, test T10) |
| What is the package-comparison threshold? | Business setting | Controls when package options appear (R4) |
| Is the 60-minute activity threshold confirmed, and is exactly 60 minutes Active? | Confirm against v5.11.0 telemetry rules | Defines Active and Inactive ([metric definitions](../05-data-and-analytics/metric-definitions.md)) |

## 4. Related documents

[FRS](functional-requirements.md) · [NFRs](non-functional-requirements.md) · [business rules](business-rules.md) · [user stories](user-stories.md) · [RTM](requirements-traceability-matrix.md)
