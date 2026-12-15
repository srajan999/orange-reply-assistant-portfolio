# Presentation outline

A 12-slide outline for presenting the case study. Each slide names its source document so the content stays tied to evidence.

| # | Slide | Key message | Source |
|---|---|---|---|
| 1 | Title | Orange Reply Assistant: a BA case study (v5.11.0) | [README](../README.md) |
| 2 | The situation | Support agents, parallel chats, scattered information, no visibility | [Business context](../01-project-discovery/business-context.md) |
| 3 | The problem | Fragmented handling, inconsistency, missing visibility; not typing speed | [Problem statement](../01-project-discovery/problem-statement.md) |
| 4 | Root causes | Fishbone across people, process, technology, information, measurement | [Root cause](../03-process-analysis/root-cause-analysis.md) |
| 5 | Stakeholders and scope | Who is involved, what is out of scope, no claimed approvals | [Stakeholders](../01-project-discovery/stakeholder-analysis.md), [scope](../01-project-discovery/objectives-and-scope.md) |
| 6 | Requirements | 10 BR, 30 FR, 10 NFR, traced | [BRD](../02-business-analysis/business-requirements-document.md), [RTM](../02-business-analysis/requirements-traceability-matrix.md) |
| 7 | AS-IS to TO-BE | The workflow before and after, and the gaps | [AS-IS](../03-process-analysis/as-is-process.md), [TO-BE](../03-process-analysis/to-be-process.md), [gaps](../03-process-analysis/gap-analysis.md) |
| 8 | The solution | Rules decide, model words, agent sends | [Solution overview](../04-solution-design/solution-overview.md), [architecture](../04-solution-design/high-level-architecture.md) |
| 9 | Analytics | KPIs, 60-minute rule, synthetic dashboard, honest limits | [KPI framework](../05-data-and-analytics/KPI-framework.md), [dashboard](../05-data-and-analytics/dashboard-requirements.md) |
| 10 | Validation | 15 tests pass; 12 UAT planned; evidence levels | [Testing strategy](../06-testing-and-validation/testing-strategy.md), [evidence](../06-testing-and-validation/evidence-register.md) |
| 11 | Outcomes and limits | About 10 vs about 20 minutes, with its limits; benefits as hypotheses | [Benefits](../08-business-outcomes/benefits-realisation.md), [limitations](../08-business-outcomes/limitations.md) |
| 12 | Risks, lessons, next steps | Top risks, lessons learned, UAT and measurement next | [Risks](../07-project-governance/risk-register.md), [lessons](../07-project-governance/lessons-learned.md) |

## Speaker notes principles

- One message per slide.
- Show the evidence level next to any number.
- Put the limitation on the same slide as the claim.
- Never show customer data, real prices or client branding.

## Visuals to use

The Mermaid diagrams in [`/diagrams`](../diagrams/), the wireframe in [dashboard requirements](../05-data-and-analytics/dashboard-requirements.md#6-wireframe-synthetic-example), and the evidence page `assets/orange-reply-visual-proof.html`.
