# Limitations

A portfolio is stronger when it states what it cannot show. These limitations apply to every claim in the repository.

## 1. Evidence limitations

| # | Limitation | Consequence |
|---|---|---|
| L1 | The handling-time comparison is not a controlled experiment | It cannot show that the tool caused the change |
| L2 | The 20-minute baseline was an informal estimate | The size of the change is uncertain |
| L3 | The 10-minute figure covers about 100 chats and several agents, over a period not recorded precisely | It describes that sample only |
| L4 | Reply quality, quotation error rate, search effort and typing time were not measured | Benefits H1 to H5 remain hypotheses |
| L5 | UAT has not been executed | Baseline claims remain unvalidated here |
| L6 | No stakeholder approved any document | No sign-off is implied |
| L7 | The 11-of-38 package count is the author's recount of an internal list that is not published | It cannot be independently checked from this repository |

## 2. Product and demo limitations

| # | Limitation | Consequence |
|---|---|---|
| L8 | The public demo uses synthetic prices and a small rule set | It illustrates rules, not production behaviour |
| L9 | The numeric price guard exists in the demo, not in the production bot | The production bot depends on the prompt and agent review for price accuracy |
| L10 | Masking is not applied on the Groq reply path | Customer phone or email may reach that model on that path |
| L11 | The roll-up rule applies at any price and can raise a quote (T10; in the SQL example by Rs 600) | The business must decide whether to restrict it |
| L12 | Supported browsers are not documented | Voice and other features may not work everywhere |
| L13 | The SQL file runs in SQLite on synthetic data; its package list has three rows | It is a demonstration, not an analysis of the real package list |

## 3. Analytics limitations

| # | Limitation | Consequence |
|---|---|---|
| L14 | Activity status is a telemetry-based indicator | It does not prove an agent is continuously working, serving customers, or using the extension |
| L15 | Network failures, browser closure, missed events and device interruptions affect status | An agent may look Inactive while working |
| L16 | Missing telemetry is not evidence of inactivity at work | Shown as No telemetry |
| L17 | The 60-minute threshold and the exactly-60 boundary are to be confirmed | Counts at the boundary could change |
| L18 | The dashboard figures in this repository come from a synthetic dataset | They show the method, not real adoption |
| L19 | Real v5.11.0 event names are not verified against the taxonomy | The taxonomy is proposed |

## 4. Scope limitations

One team, one setting, one baseline version. The project does not claim the results generalise to other teams or businesses, or that it was run as a formal enterprise project.

## 5. How to read results with these limits

Use "observed" for what was seen, "demonstrated" for what the tests show, and "hypothesis" for the rest. Never "proved", "saved" or "increased productivity by" without evidence at level E1 and a stated method ([evidence register](../06-testing-and-validation/evidence-register.md)).
