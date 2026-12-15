# Event taxonomy

Every analytical event has a documented definition. Names below are the **proposed** taxonomy for this portfolio; they are to be validated against the real v5.11.0 event names (see [baseline](../04-solution-design/version-5.11.0-baseline.md)).

All events carry the required fields in the [data dictionary](data-dictionary.md): `event_id`, `event_type`, `agent_id`, `session_id`, `event_timestamp`, `feature_name`, `event_status`, `environment`. The table lists what is specific to each event.

| Event name | Business meaning | Trigger condition | Required fields | Optional fields | Reporting use | Data-quality expectation |
|---|---|---|---|---|---|---|
| `session_start` | An agent began using the assistant | The assistant is opened and a session ID is created | Core fields; `feature_name = session` | none | Active sessions, session starts | One per session ID; precedes other events in that session |
| `session_end` | An agent finished using the assistant | The assistant is closed or the session expires cleanly | Core fields; `feature_name = session` | none | Session ends; session length where both exist | May be missing when a browser closes (expected; not an error) |
| `ai_reply_requested` | The agent asked for an AI-prepared reply | The agent requests a draft | Core fields; `feature_name = ai_assistance` | none | AI assistance usage and adoption | `event_status` is `recorded` or `rejected` (for example a draft refused by the guard) |
| `quotation_prepared` | A quotation was produced | The quotation workflow returns a quote | Core fields; `feature_name = quotation` | none | Quotation-related usage | One per quote; no price or customer content stored |
| `package_suggested` | A package option was shown | The comparison produced a cheaper option | Core fields; `feature_name = package_suggestion` | none | Package suggestion usage | Follows a `quotation_prepared` event in the same session |
| `library_article_used` | The agent reused stored wording | An articulation is inserted from the offline library | Core fields; `feature_name = offline_library` | none | Offline library usage | Counts use, not a live AI call |
| `dictation_used` | The agent used voice input | A transcription is produced for review | Core fields; `feature_name = voice_dictation` | none | Voice and dictation usage | Transcript text is not stored in telemetry |

## Rules

1. Events carry **no customer content**: no names, phone numbers, emails, chat text, prices or transcripts.
2. `agent_id` is a pseudonymous identifier. It cannot be tied to a person without a separate mapping held by the process owner.
3. Only qualifying events (`event_status = recorded`) count for activity, adoption and feature usage.
4. An event that does not match this taxonomy is flagged under the [data-quality framework](data-quality-framework.md), not silently dropped.
5. Adding an event name is a change request ([change control](../07-project-governance/change-control.md)).
