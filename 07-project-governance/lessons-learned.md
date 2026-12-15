# Lessons learned

Drawn from what actually happened in this project.

| # | Lesson | What happened | What to do next time |
|---|---|---|---|
| 1 | Check assumptions against the data | A rule assumed every package contained a CBC-type test; recounting showed 11 of 38 did not | Test each rule's assumption against the source data, and re-check when the data changes |
| 2 | Correct your own numbers in public | An earlier count of 17 was wrong and was withdrawn | Re-derive any count before publishing it; say when a figure is corrected |
| 3 | Measure the baseline before you change anything | The 20-minute baseline was an estimate, so the improvement cannot be proven | Record handling time for a comparable period before introducing a change |
| 4 | Do not trust a model to follow a pricing instruction | A prompt that says "do not invent prices" is a request, not a control | Check every drafted number in code (price guard) |
| 5 | Mask data on every path | Masking covered some model calls but not the Groq reply path | List every place data leaves the system and apply the control to all |
| 6 | A rule can help in one case and hurt in another | Roll-up lowers some quotes and raises others (T10) | Show the trade-off to the business and let the owner decide |
| 7 | Define a metric before you chart it | "Active" needs a time window, a boundary and stated limits | Write the definition, then build the dashboard |
| 8 | Separate observed from inferred | Missing telemetry is not proof of idleness | Show "No telemetry" as its own state |
| 9 | Keep the public demo clearly separate | Readers could mistake the demo for the product | Label it, keep it in its own folder, state the version |
| 10 | Separate tests that ran from tests that are planned | Automated tests pass; UAT has not run | Never put both in one count |

## What went well

- Reusing verified findings (the 15 tests, the package check) rather than rewriting them.
- Writing expected results for the synthetic dataset before building any view of it.

## What to improve

- Run the UAT and update the RTM.
- Confirm real v5.11.0 event names and the activity rule.
- Repeat the Git-history scan before each publication (first scan 2026-12-16 was clean).
