# Use cases

| ID | Use case | Primary actor | Supports |
|---|---|---|---|
| UC-01 | Prepare a customer response | Support agent | BR-002, US-001 |
| UC-02 | Prepare a quotation | Support agent | BR-003, US-002 |
| UC-03 | Get package guidance | Support agent | BR-004, US-003 |
| UC-04 | Dictate input by voice | Support agent | BR-005, US-004 |
| UC-05 | Reuse offline articulation | Support agent | BR-006, US-001 |
| UC-06 | Review adoption and activity | Operations manager, team leader | BR-007 to BR-009, US-005 |

## UC-01 Prepare a customer response

- **Preconditions:** a customer message is open in the chat.
- **Main flow:** 1. The agent asks for assistance. 2. The solution checks whether the rules can answer (serviceability, tests, quotation, booking step). 3. If the rules cannot, a language model drafts wording from the chat facts, the approved price list and the rules. 4. A draft is shown. 5. The agent edits it. 6. The agent sends it. 7. A usage event is recorded.
- **Alternative flows:** A2 Information missing: the draft asks the customer for it. A3 AI unavailable: the agent uses the offline library (UC-05). A4 Draft states an unsupported price: it is rejected (guard demonstrated in the demo).
- **Postconditions:** the message is sent by the agent only.

## UC-02 Prepare a quotation

- **Preconditions:** the customer's city and requested tests are known.
- **Main flow:** 1. The solution looks up each price. 2. It rolls parts up into a bigger test where rule R1 applies. 3. It totals the quote. 4. If above the threshold, it compares package options (UC-03). 5. The agent reviews the quote and shares it.
- **Alternative flows:** A1 A price is missing: the test is listed as unavailable and excluded from the total; the agent checks with a senior. A2 A bigger test is already requested: its parts are absorbed.
- **Postconditions:** a reviewable quotation with no invented price.

## UC-03 Get package guidance

- **Preconditions:** a quote exists and exceeds the threshold.
- **Main flow:** 1. The solution compares one- and two-package options with the individual total. 2. It shows the cheapest option with the saving, plus any uncovered tests as add-ons. 3. The agent decides whether to present it.
- **Alternative flow:** No option is cheaper: the individual quote stays.

## UC-04 Dictate input by voice

- **Preconditions:** the browser and device support voice input.
- **Main flow:** 1. The agent starts dictation. 2. Speech is transcribed. 3. The transcript is shown for review. 4. The agent corrects and uses it.
- **Alternative flow:** Voice is unavailable or fails: a message is shown and typing continues.

## UC-05 Reuse offline articulation

- **Main flow:** 1. The agent searches the stored library. 2. Chooses suitable wording. 3. Inserts and edits it. No live AI request is needed.

## UC-06 Review adoption and activity

- **Actor:** operations manager or team leader.
- **Main flow:** 1. Open the dashboard. 2. Choose a reporting period and filters. 3. Review adoption, activity status and feature use. 4. Read the metric definitions and limitations. 5. Choose training or improvement actions.
- **Alternative flow:** Telemetry is missing for an agent: the dashboard shows No telemetry and the limitation, not an inference of inactivity at work.
