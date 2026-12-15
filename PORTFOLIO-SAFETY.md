# Portfolio safety statement

This repository is public. It is built so that nothing in it can harm an employer, a client or a customer.

## What is never published

- Production source code, or code that reveals its internals.
- Credentials, keys, private endpoints, authentication headers or production secrets.
- Customer-identifiable information.
- Confidential pricing, internal price lists, or internal operating manuals and scripts.
- Unapproved screenshots, or screenshots with customer or internal data.
- Client logos, trademarks or branding assets.

## What is published

- Analysis and documentation written at an approved level of abstraction.
- **Synthetic** data: invented prices, tests, packages, agent IDs and events, labelled as synthetic.
- A small public demo of the quotation rules, separate from the production product.
- Two internal facts, shared as counts only: 11 of 38 packages lacked a CBC-type test, and the author's own handling-time figures.

## Publication checklist

Run before any push to `main`.

| # | Check | Related risk |
|---|---|---|
| 1 | No secrets, keys or endpoints in any file or in Git history | R-001 |
| 2 | No customer data, phone numbers or emails (the demo redacts both) | R-001 |
| 3 | All prices, packages and telemetry are labelled synthetic | R-001, R-007 |
| 4 | No claim of approval, deployment or ROI that lacks evidence | R-006 |
| 5 | Demo is labelled as separate from production; version is v5.11.0 | R-007 |
| 6 | Screenshots are approved and redacted, or absent | R-001 |
| 7 | No client logos; project name presented neutrally | R-009 |
| 8 | Every quantitative claim has an evidence level in the [evidence register](06-testing-and-validation/evidence-register.md) | R-006 |

## Current status of the checklist

| Check | Status |
|---|---|
| 1 | Verified 2026-12-16: all 10 commits scanned for keys, tokens and private endpoints with no findings. The deleted `dashboard/` workbook is identical to the current synthetic workbook. Repeat before each push |
| 2 to 5, 7, 8 | Applied during the documentation rebuild |
| 6 | No screenshots are published, so UAT-012 has nothing to review yet |

## If something sensitive is found

Remove it, rewrite history if it was committed, rotate any exposed credential, and record the event in the [RAID log](07-project-governance/RAID-log.md).
