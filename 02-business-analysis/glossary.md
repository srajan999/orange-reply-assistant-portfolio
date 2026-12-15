# Glossary

| Term | Meaning |
|---|---|
| Agent | A customer-support agent who handles chats |
| Articulation | Stored, approved wording an agent can reuse in a reply |
| Basket | The set of tests a customer asks about in one chat |
| Roll-up | Quoting two or more parts as the bigger test that contains them (rule R1) |
| Panel | A larger test that contains several smaller tests |
| Package | A bundle of tests sold at one price |
| Coverage | A test is covered when a package contains it or a listed alternative |
| Threshold | The basket value above which package comparison applies; a business setting |
| CBC / ESR | Complete Blood Count / Erythrocyte Sedimentation Rate; the CBC-type check found 11 of 38 packages without one |
| Price guard | A check that rejects any drafted price the rules did not produce (FR-005) |
| Rules engine | The part that decides facts: tests, prices, package option, booking step |
| AI drafting layer | The language-model part that writes wording from facts the rules supply |
| Telemetry | Usage events sent by the assistant for reporting |
| Event | One recorded action with a defined meaning ([taxonomy](../05-data-and-analytics/event-taxonomy.md)) |
| Qualifying event | An event with status `recorded` that follows the taxonomy |
| Session | A period of use identified by a session ID |
| Active | Qualifying telemetry received within the previous 60 minutes |
| Inactive | No qualifying telemetry for more than 60 minutes |
| No telemetry | No qualifying event exists for the agent; not evidence of inactivity at work |
| Telemetry coverage | Share of expected reporting records received and processed |
| Feature adoption rate | Eligible agents using a feature divided by all eligible agents |
| Synthetic data | Invented data used so that no real data is published |
| Baseline | v5.11.0, the final, frozen product version |
| BRD / FRS / NFR | Business Requirements Document / Functional Requirements Specification / Non-Functional Requirements |
| RTM | Requirements Traceability Matrix |
| UAT | User Acceptance Testing |
| RAID | Risks, Assumptions, Issues, Dependencies |
| MoSCoW | Must, Should, Could, Won't prioritisation |
| Demonstrated / Baseline claim / Proposed | Evidence status labels used in this repository |
