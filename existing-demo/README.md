# Existing public demo

> **This is a small, synthetic illustration of the quotation rules and the AI reply guard. It is not the Orange Reply Assistant production system (v5.11.0), which is private.**

| Folder | Content |
|---|---|
| `src/` | `quote.js` (quotation and package rules), `ai-reply.js` (price guard, masking, key handling), `demo.js` |
| `tests/` | 15 scenario tests |
| `data/` | Synthetic prices and packages. Invented values |
| `sql/` | The same quotation report in SQL |
| `analysis/` | Excel workbook of the rules and the handling-time record (synthetic prices) |

## Run

Requires Node.js 18 or later. No dependencies.

```bash
npm test
npm run demo
node src/demo.js "Sodium" "Potassium" "Vitamin D"
```

## What the demo shows, and what it does not

| Shows | Does not show |
|---|---|
| Roll-up, coverage, threshold and cheaper-only package rules | Production code, live price services, real data |
| A numeric price guard on drafted text | That the production bot has the same guard |
| Masking of phone and email before model use | Masking on the Groq reply path in production |

Business rules: [02-business-analysis/business-rules.md](../02-business-analysis/business-rules.md). Test results: [06-testing-and-validation/automated-test-results.md](../06-testing-and-validation/automated-test-results.md).
