# Data dictionary

The public portfolio uses **synthetic identifiers and fictional records** only.

## 1. Event record

| Field | Description | Type | Required | Allowed values / format | Example (synthetic) |
|---|---|---|---|---|---|
| `event_id` | Unique event identifier | text | Yes | Unique across the table | `E-0014` |
| `event_type` | Name of the recorded action | text | Yes | A name from the [taxonomy](event-taxonomy.md) | `dictation_used` |
| `agent_id` | Pseudonymous agent identifier | text | Yes | `AG-` plus a number; never a real name or email | `AG-004` |
| `session_id` | Session reference | text | Yes | `S-` plus a number | `S-004` |
| `event_timestamp` | Time the event occurred | timestamp | Yes | ISO 8601, UTC | `2026-01-15T11:00:00Z` |
| `feature_name` | Relevant feature category | text | Yes | `session`, `ai_assistance`, `quotation`, `package_suggestion`, `offline_library`, `voice_dictation` | `voice_dictation` |
| `event_status` | Processing or event outcome, where applicable | text | Yes | `recorded` (qualifying) or `rejected` (not qualifying) | `recorded` |
| `environment` | Approved environment classification | text | Yes | `synthetic` in this repository | `synthetic` |

## 2. Agent record

| Field | Description | Allowed values |
|---|---|---|
| `agent_id` | Same pseudonymous identifier as above | `AG-001` to `AG-010` |
| `registered` | Whether the agent account is configured for the solution | `Y` / `N` |
| `eligible_for_feature_adoption` | Whether the agent counts in the denominator of the adoption rate | `Y` / `N` |
| `environment` | Environment classification | `synthetic` |

## 3. Derived fields (calculated, not stored)

| Field | Calculation |
|---|---|
| Latest qualifying event | Maximum `event_timestamp` per agent or session where `event_status = recorded` |
| Minutes since last event | Reference time minus latest qualifying event |
| Activity status | Active if 60 minutes or less; Inactive if more; No telemetry if no qualifying event |

## 4. Privacy notes

No customer data, prices, chat text or transcripts are held in event records. The mapping between `agent_id` and a real person, if one exists in a real rollout, is held outside this dataset by the process owner.
