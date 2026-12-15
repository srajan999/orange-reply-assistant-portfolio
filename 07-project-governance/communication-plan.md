# Communication plan

Proposed. It describes how a real rollout would communicate; it does not claim these meetings took place.

| Audience | Message | Format | Frequency | Owner | Feedback |
|---|---|---|---|---|---|
| Agents | What the assistant does, what it will not do, known limits | Short guide; example chats; 15-minute walkthrough | At release and on change | Project creator, team leader | In-tool note; UAT debrief |
| Team leaders | Adoption by agent; consistency issues; training gaps | One-page weekly summary from the dashboard | Weekly | Project creator | Weekly review |
| Operations management | Aggregated adoption and benefit evidence, with limits | Monthly dashboard review | Monthly | Project creator | Review notes in the decision log |
| Technical stakeholders | Architecture, dependencies, security design | Design review | At design change | Project creator | Review comments |
| Process owner | Rule decisions, threshold decisions, data currency | Rule review session | At each rule or content change | Project creator | Decision log |
| Compliance / security | Data flows, masking, key handling, retention | Governance review | At design change; before external use | Project creator | Governance review notes |
| Public readers (recruiters, hiring managers) | Business problem, analysis, evidence and limits | This repository | At each publication | Project creator | Repository issues |

## Principles

1. Say what the evidence supports, and its limit, every time a number is used.
2. Bad news travels first: a defect, a gap or a retracted figure is reported at once.
3. Raise decisions that belong to the process owner; do not make them on their behalf.
4. Public communication follows the [safety statement](../PORTFOLIO-SAFETY.md).

## Escalation route

Agent → team leader → operations management → process owner → compliance / security (for data issues).
