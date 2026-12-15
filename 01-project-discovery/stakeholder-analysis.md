# Stakeholder analysis

Stakeholders are split into **actual participants**, **intended users** and **hypothetical implementation stakeholders**. **No approval or sign-off from any hypothetical stakeholder is claimed.**

## 1. Register

| Stakeholder | Group | Interest | Influence | Responsibility / concern |
|---|---|---|---|---|
| Project creator | Actual participant | High | High | Business analysis, solution design, documentation |
| Customer-support agents | Actual participants (several used the tool) and intended users | High | Medium | Usability, response preparation, workflow efficiency |
| Team leaders | Intended users | High | Medium–High | Consistency, agent adoption, operational performance |
| Operations management | Intended users | High | High | Productivity visibility, process improvement |
| Technical stakeholders | Hypothetical | Medium–High | Medium | Integration feasibility, reliability, security |
| Client / process owner | Hypothetical | High | High | Business-rule accuracy, confidentiality, operational suitability |
| Compliance / security stakeholders | Hypothetical | High | High | Data handling, access controls, governance |

```mermaid
quadrantChart
    title Interest and influence
    x-axis Low influence --> High influence
    y-axis Low interest --> High interest
    quadrant-1 Manage closely
    quadrant-2 Keep informed
    quadrant-3 Monitor
    quadrant-4 Keep satisfied
    Agents: [0.5, 0.9]
    Team leaders: [0.65, 0.9]
    Operations management: [0.85, 0.9]
    Technical stakeholders: [0.55, 0.7]
    Process owner: [0.9, 0.88]
    Compliance and security: [0.9, 0.85]
    Project creator: [0.9, 0.95]
```

## 2. Engagement approach (proposed)

| Stakeholder | Information requirements | Communication frequency | Review and approval | Feedback method | Escalation route | Decision ownership |
|---|---|---|---|---|---|---|
| Agents | How features work; known limits; what changed | At release and on change | Usability acceptance in UAT | In-tool note; UAT debrief | Team leader | Advisory on usability |
| Team leaders | Adoption by agent; consistency issues; training gaps | Weekly | Review adoption KPIs; confirm reply and quotation quality in UAT | Weekly review; defect log | Operations management | Training actions |
| Operations management | Aggregated usage and benefit evidence | Monthly | Review dashboard definitions and benefit claims | Dashboard review | Process owner | Extend, change or retire the tool |
| Technical stakeholders | Dependencies, boundaries, security design | At design change | Review architecture and dependency register | Design review | Process owner | Technical feasibility |
| Client / process owner | Rule accuracy; confidentiality; data use | At each rule or content change | Approve business rules, price and package sources, public disclosure | Rule review sessions | Compliance / security | Business rules and thresholds |
| Compliance / security | Data flows, masking, key handling, retention | At design change; before external use | Approve data-handling and AI-governance controls | Governance review | Process owner | Data-handling policy |
| Project creator | All of the above | Continuous | Prepares and maintains documentation | n/a | n/a | Documentation content |

The detailed communication calendar is in the [communication plan](../07-project-governance/communication-plan.md).

## 3. Rules for stakeholder claims

- A document is not called approved unless approval happened and is recorded in the [decision log](../07-project-governance/decision-log.md).
- Any measurement attributed to agents or managers states sample size and period.
- Decisions that belong to the process owner (package threshold, roll-up rule, activity threshold) are shown as **open decisions**, not made by the analyst.
