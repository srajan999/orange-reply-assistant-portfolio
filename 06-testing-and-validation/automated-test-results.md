# Automated test results

These automated tests are **not** the UAT. They check the quotation rules and the AI reply guard on synthetic data. The UAT scenarios are in the [UAT test cases](UAT-test-cases.md) and are planned, not executed.

The tests run against the synthetic rules in `existing-demo/src/quote.js` and the reply guard in `existing-demo/src/ai-reply.js`. The results below are the output of `npm test` run from `existing-demo/` on 2026-12-16 after the repository restructure. Re-run with `cd existing-demo && npm test` to confirm. The Excel workbook in `existing-demo/analysis/` records the rule tests T1 to T10; T11 to T15 cover the AI layer.

| ID | Scenario | Expected | Actual | Status |
|---|---|---|---|---|
| T1 | Sodium and potassium requested | Kidney Function Panel Rs 800, covering both | As expected | Pass |
| T2 | Sodium only | Sodium stays as an individual test | As expected | Pass |
| T3 | Kidney panel and its parts requested | Only the panel is kept | As expected | Pass |
| T4 | Panel has no price, two parts requested | Parts are kept | As expected | Pass |
| T5 | CBC covered by CBC with ESR | Covered | As expected | Pass |
| T6 | CBC, Vitamin D and Thyroid (Rs 1,950) | Essential Checkup Rs 900 + Thyroid Rs 800 = Rs 1,700, saving Rs 250 | As expected | Pass |
| T7 | Sodium and calcium (below threshold) | No package comparison | As expected | Pass |
| T8 | Vitamin D and Thyroid (Rs 1,700), no cheaper option | Individual quote kept | As expected | Pass |
| T9 | Unknown test in basket | Reported as unavailable, total excludes it | As expected | Pass |
| T10 | Sodium, potassium, Vitamin D, Thyroid | Panel rolled up; total Rs 2,500; no cheaper package; individual quote | As expected | Pass |
| T11 | Draft quotes Rs 1,700 and Rs 250 from the quote | Guard accepts | As expected | Pass |
| T12 | Draft quotes Rs 1,650, not produced by the rules | Guard rejects, reports Rs 1,650 | As expected | Pass |
| T13 | Chat request with no key; key not in request body | Refused; key absent from body | As expected | Pass |
| T14 | Prompt built from the engine's prices | Lists engine prices; forbids invented prices | As expected | Pass |
| T15 | Phone number and email in a transcript | Replaced by [phone] and [email]; space kept | As expected | Pass |

**Result:** 15 passed, 0 failed.

## Demonstration output (`node src/demo.js "Sodium" "Potassium" "Vitamin D" "Thyroid Profile"`)
```
Basket: Sodium, Potassium, Vitamin D, Thyroid Profile  (illustrative threshold 1000)
  test    Vitamin D                   Rs 900
  test    Thyroid Profile             Rs 800
  test    Kidney Function Panel       Rs 800
  Total: Rs 2500  (individual tests)
```

## Traceability

| Tests | Requirements | Rules |
|---|---|---|
| T1 to T4, T10 | FR-007, FR-008, FR-009, FR-027, NFR-008 | R1, R2, R6 |
| T5 | FR-028 | R3 |
| T6 to T8 | FR-011 | R4, R5 |
| T9 | FR-009 | R6 |
| T11, T12, T14 | FR-005, BR-010 | R7 |
| T13 | NFR-004 | none |
| T15 | FR-030, NFR-005 | none |

## Not tested here
- Live pricing service, chat-page behaviour, and model output. These need an end-to-end run in the real tool, which is outside this public repository.
