# Assumptions and constraints

The portfolio standard requires assumptions to be kept apart from verified facts.

## 1. Constraints

| ID | Constraint | Effect |
|---|---|---|
| C-1 | Version 5.11.0 is the final product baseline | Requirements describe and analyse it; no new features are requested |
| C-2 | The public repository is a documentation-led portfolio | The demo is a small illustration only |
| C-3 | The production implementation remains private | No source, endpoints or secrets are published |
| C-4 | Public demonstration material is synthetic or appropriately redacted | All prices, packages and telemetry are invented |
| C-5 | Internal operational rules are not reproduced unless explicitly authorised | Rules are described at an approved level of abstraction |
| C-6 | The public quotation demo is distinct from the private production solution | Documents say which is which |

## 2. Assumptions (not verified here)

| ID | Assumption | Why it matters | How it would be verified |
|---|---|---|---|
| A-1 | Prices and package contents are current in the source the system reads | Wrong prices produce wrong quotes | Reconcile against the owner's source at each change |
| A-2 | The package-comparison threshold is a business setting | Controls when package options appear | Process owner confirms the value |
| A-3 | Agents make the final decision and send the reply | Basis of human-in-the-loop controls | Observed in production behaviour (R8); confirm in UAT |
| A-4 | Voice input depends on the browser and device | Voice may be unavailable in some environments | Documented compatibility list (NFR-007) |
| A-5 | Telemetry events are received reliably enough to show activity | Activity status depends on it | Data-quality checks and coverage metric |
| A-6 | The 60-minute activity window is the agreed telemetry recency threshold | Defines Active and Inactive | Confirm against v5.11.0 telemetry rules |

## 3. Verified facts available in this repository

| Fact | Basis |
|---|---|
| 15 automated scenario tests pass on synthetic data | Reproducible: `cd existing-demo && npm test` |
| The price guard and quotation rules behave as listed in [test results](../06-testing-and-validation/automated-test-results.md) | Same |
| 11 of 38 packages lacked a CBC-type test | Author's recount of the internal list; names not shared |
| Booking chats averaged about 10 minutes after the change, about 100 chats, several agents | Author's own records; not a controlled comparison |

## 4. Known gaps (stated openly)

- The production bot has no numeric price guard on drafted replies; the demo shows one.
- The Groq reply path sends the raw transcript; masking applies to the other AI calls.
- Reply quality on real chats has not been measured.
- The earlier handling-time figure of about 20 minutes was an informal estimate, not a measured baseline.

Detail: [AI layer](../04-solution-design/ai-layer.md) and [limitations](../08-business-outcomes/limitations.md).
