# Analytics strategy

## 1. Purpose

Give management a trustworthy, aggregated view of how the assistant is adopted and which capabilities are used, so that training and improvement decisions rest on defined evidence (BR-007, BR-008, BR-009).

## 2. Principles

1. **Define before display.** No figure appears without a written definition ([metric definitions](metric-definitions.md)).
2. **Observed is not inferred.** Telemetry is shown as observed; any inference is labelled (FR-023).
3. **Aggregate by default.** The dashboard serves management with aggregated views; no customer content is collected.
4. **Limits travel with the number.** Every metric carries its known limitation.
5. **Synthetic in public.** The public portfolio uses a synthetic dataset only.

## 3. Reporting questions

| # | Question | Audience | KPI |
|---|---|---|---|
| Q1 | How many registered agents actually use the assistant? | Operations management | Agents with recorded usage |
| Q2 | Which features are used, and which are not? | Team leaders | Feature adoption, usage distribution |
| Q3 | Who is using it right now? | Team leaders | Active and inactive sessions |
| Q4 | Are people coming back? | Operations management | Repeat usage, trends |
| Q5 | Where might training help? | Team leaders | Adoption patterns, underutilised capabilities |
| Q6 | Can I trust these figures? | Everyone | Telemetry coverage, data-quality notes |

## 4. Data lifecycle

Capture (defined events) → validate (taxonomy and quality checks) → calculate (metric definitions) → present (dashboard with limits) → review (stakeholders). See the analytics flow in [data flow](../04-solution-design/data-flow.md#2-analytics-data-flow).

## 5. Governance

| Item | Owner (proposed) |
|---|---|
| Event taxonomy changes | Process owner, via change control |
| Metric definitions | Operations management with the project creator |
| Activity threshold | Process owner |
| Data-quality issues | Project creator logs in the RAID log |

## 6. What is and is not claimed

The telemetry and dashboard are described in v5.11.0 by the author (baseline claim). This repository supplies definitions, a synthetic dataset and expected results, not live data. Real figures are not published.

Related: [KPI framework](KPI-framework.md) · [dashboard requirements](dashboard-requirements.md) · [data dictionary](data-dictionary.md)
