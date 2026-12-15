# Feature documentation

Business-level description of each feature. No implementation detail.

| Feature | Description | Key rules | Requirements | Status |
|---|---|---|---|---|
| AI-assisted replies | Draft wording from chat facts and approved prices; agent edits and sends | R7, R8 | FR-001 to FR-006 | Baseline claim; guard demonstrated in the demo |
| Quotation | Lookup, roll-up, total, with missing prices reported | R1, R2, R6 | FR-007 to FR-010, FR-026, FR-027 | Demonstrated (synthetic) |
| Package guidance | Compare one- and two-package options above the threshold; show only if cheaper; add uncovered tests as add-ons | R3, R4, R5 | FR-011 to FR-013, FR-028 | Demonstrated (synthetic) |
| Voice dictation | Transcribe speech for review and editing | none | FR-014 to FR-016 | Baseline claim |
| Offline articulation library | Search and reuse stored approved wording | none | FR-017, FR-018 | Baseline claim |
| Per-chat memory | Keep city, tests, quote and stage for each chat; last 24 hours only | none | FR-024, FR-025 | Baseline claim |
| Booking-step guidance | Show the next step in the booking workflow | none | FR-029 | Baseline claim |
| Usage telemetry | Record defined events | none | FR-019 | Baseline claim |
| Management dashboard | Aggregate adoption, activity and feature use | none | FR-020 to FR-023 | Baseline claim |

## Worked quotation examples (synthetic prices)

| Basket | Result | Rule | Test |
|---|---|---|---|
| Sodium and potassium | Kidney Function Panel Rs 800 | R1 | T1 |
| CBC, Vitamin D, Thyroid Profile (individual Rs 1,950) | Essential Checkup Rs 900 + Thyroid Profile Rs 800 = Rs 1,700, saving Rs 250 | R4, R5 | T6 |
| Vitamin D and Thyroid Profile (Rs 1,700) | No cheaper option; individual quote kept | R5 | T8 |
| Sodium, potassium, Vitamin D, Thyroid Profile | Panel rolled up; Rs 2,500; no cheaper package | R1, R5 | T10 |
| Unknown test | Listed as unavailable; excluded from the total | R6 | T9 |

Rule T10 illustrates a trade-off: rolling parts into a panel gave a Rs 2,500 quote, which can cost more than the separate small tests. This is the open decision for the process owner.
