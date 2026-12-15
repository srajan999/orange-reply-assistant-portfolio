# Solution overview

Orange Reply Assistant is an operational assistance layer for customer-support agents. It was designed around one principle: **the rules decide the facts, the language model writes the words, and the agent decides what is sent.**

> Status labels follow the [README](../README.md#14-status-labels-used-in-this-repository). Only the quotation rules and the reply guard are demonstrated in this repository; the rest of v5.11.0 is a baseline claim by the author.

## What it does

| Capability | What the agent gets | Requirements |
|---|---|---|
| AI-assisted response preparation | A reviewable, structured draft | BR-002 |
| Structured quotation assistance | A quote from approved prices; missing prices reported, never guessed | BR-003 |
| Package guidance | A cheaper package option, shown only if genuinely cheaper | BR-004 |
| Voice interaction | Dictation with a transcript to review | BR-005 |
| Offline articulation library | Approved wording without a live AI request | BR-006 |
| Usage telemetry and analytics | Defined events feeding an aggregated dashboard | BR-007 to BR-009 |
| Governance controls | Human review, price guard, masking, key handling | BR-010 |

## Design principles

1. **Rules before model.** Anything the rules can answer is answered by the rules ([AI layer](ai-layer.md)).
2. **Human in control.** The assistant inserts text; it never sends.
3. **No invented numbers.** A price must come from the approved list.
4. **Definitions before dashboards.** Every metric is defined before it is shown ([metric definitions](../05-data-and-analytics/metric-definitions.md)).
5. **Honest limits.** Activity is a telemetry indicator, not proof of work.

## What is in this repository

| Item | Nature |
|---|---|
| Analysis and documentation | The deliverable |
| `existing-demo/` | Small, synthetic demonstration of the quotation rules and reply guard. **Not the production system** |
| Production extension and dashboard | Private; not published |

Related: [capability model](capability-model.md) · [architecture](high-level-architecture.md) · [data flow](data-flow.md) · [integration overview](integration-overview.md) · [feature documentation](feature-documentation.md) · [v5.11.0 baseline](version-5.11.0-baseline.md)
