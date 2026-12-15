# KPI framework

The dashboard is a business reporting solution, not a collection of counters. Each KPI has a purpose, a definition ([metric definitions](metric-definitions.md)), a question it answers and a limitation. Synthetic values are for illustration only (reference time 2026-01-15 12:00 UTC).

## 1. KPIs by category

### Adoption
| KPI | Question answered | Definition | Synthetic value |
|---|---|---|---|
| Registered agents | How many agents could use it? | Agent accounts configured | 10 |
| Agents with recorded usage | How many did? | Distinct agents with a qualifying event in the period | 8 |
| Feature adoption rate | Which features do eligible agents use? | Eligible agents using a feature ÷ eligible agents | AI 40%, library 40%, voice 30%, quotation 30%, package 20% |
| Repeat usage | Do agents come back? | Agents with 2 or more feature events | 5 |

### Activity
| KPI | Question answered | Definition | Synthetic value |
|---|---|---|---|
| Active sessions | Who is using it now? | Sessions with qualifying telemetry within 60 minutes | 5 |
| Inactive sessions | Who has gone quiet? | Sessions with none for more than 60 minutes | 4 |
| Session starts and ends | How often is it opened and closed cleanly? | Counts of `session_start` and `session_end` | 8 starts, 1 end in the period |
| Last recorded telemetry | How recent is each agent's last signal? | Latest qualifying event per agent | See [metric definitions](metric-definitions.md) |

### Feature utilisation
| KPI | Definition | Synthetic events (agents) |
|---|---|---|
| AI assistance usage | `ai_reply_requested` events with status recorded | 5 (4 agents) |
| Voice and dictation usage | `dictation_used` | 4 (3 agents) |
| Offline library usage | `library_article_used` | 4 (4 agents) |
| Quotation-related usage | `quotation_prepared` | 3 (3 agents) |
| Package suggestion usage | `package_suggested` | 2 (2 agents) |

### Operational analysis
| KPI | Question answered | Limitation |
|---|---|---|
| Usage distribution by feature | Where is the effort going? | Counts use, not value |
| Usage trends over time | Is adoption growing? | Needs several periods; one day only here |
| Agent adoption patterns | Who needs training or support? | Not a performance rating |
| Underutilised capabilities | What is not being used? | Low use may mean low need, not failure |
| Data coverage and telemetry reliability | Can the figures be trusted? | See [data-quality framework](data-quality-framework.md) |

## 2. How the KPIs map to requirements and hypotheses

| KPI group | Requirements | Hypothesis |
|---|---|---|
| Adoption | BR-007, BR-009 | H6 |
| Activity | BR-008 | H6 |
| Feature utilisation | BR-009 | H5, H6 |
| Operational analysis | BR-007, BR-009 | H6 |

## 3. What these KPIs do not measure

They do **not** measure productivity, handling time, response quality or customer satisfaction. Those are benefits measures ([benefits realisation](../08-business-outcomes/benefits-realisation.md)) and need their own evidence.

## 4. Misuse guard

KPIs must not be used to judge individual agents without context. Activity is a telemetry indicator and cannot show that an agent is, or is not, working ([risk R-004](../07-project-governance/risk-register.md)).
