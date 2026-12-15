# Integration overview

Kept at an approved abstraction level: no endpoints, credentials, headers or secrets.

## 1. External dependency register

| ID | Dependency | Used for | Risk if unavailable | Fallback | Related risk |
|---|---|---|---|---|---|
| D-1 | Agent chat tool (browser) | Where the assistant operates | Assistant not usable | None; the workflow reverts to AS-IS | R-008 |
| D-2 | Approved prices and packages source | Quotations, package guidance, prompt | Wrong or missing quotes | Missing price reported as unavailable; agent checks with a senior | R-003 |
| D-3 | Reply language model | Wording for questions the rules cannot answer | No drafts | Offline library; rules-based answers | R-010 |
| D-4 | Suggestion and rewrite language model | Suggestions and rewrites | No suggestions | Agent writes manually | R-010 |
| D-5 | Browser voice capability | Dictation | No dictation | Typing | R-005 |
| D-6 | Telemetry store and dashboard | Usage reporting | No reporting | None; reporting gap | R-005 |

The production bot uses a Groq-hosted model for replies the rules do not cover and a Claude model for suggestions and rewrites. This is stated for transparency; no configuration is shown.

## 2. Integration boundaries

| Boundary | In | Out |
|---|---|---|
| Assistant and chat tool | Reads the conversation; inserts text into the message box | Never presses send |
| Assistant and models | Sends masked context, facts and prices | Receives wording only; guard checks prices |
| Assistant and reference data | Reads approved data | Never writes to it |
| Assistant and telemetry | Emits defined events | No customer content |

## 3. Compatibility (NFR-007)

Supported browsers and environments are **not yet documented** in this repository. Voice depends on browser and device (A-4). This is an open documentation item.

## 4. Out of scope

New integrations and API changes are out of scope for v5.11.0 ([scope](../01-project-discovery/objectives-and-scope.md#4-out-of-scope)). Any such request goes through [change control](../07-project-governance/change-control.md).
