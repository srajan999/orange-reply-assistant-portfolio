# UAT plan

**Status: planned. No UAT has been executed.** This plan shows how requirements would be validated.

## 1. Objective

Confirm that the assistant meets the business requirements in realistic use, and that the agent, team leader and operations manager can rely on it.

## 2. Scope

The 12 scenarios in [UAT test cases](UAT-test-cases.md), covering BR-001 to BR-010. v5.11.0 is frozen, so UAT would **observe and report**; findings become change requests, not patches.

## 3. Roles (proposed)

| Role | Responsibility |
|---|---|
| Test lead (project creator) | Prepare cases, run or witness them, record results |
| Agent testers | Run UAT-001 to UAT-007 and judge usability |
| Team leader | Review reply and quotation quality; confirm status rules (UAT-008 to UAT-010) |
| Operations manager | Review the dashboard (UAT-011) |
| Process owner | Approve business rules and the activity boundary; sign off disclosure (UAT-012) |
| Compliance / security | Confirm data handling in UAT-007 and UAT-012 |

No tester or approver is named because none has been engaged.

## 4. Entry and exit criteria

| | Criteria |
|---|---|
| Entry | Test environment available; synthetic data loaded; cases reviewed; baseline version recorded (v5.11.0) |
| Exit | All Must Have scenarios executed; no open critical defect; results recorded in the [evidence register](evidence-register.md); open items logged in the [RAID log](../07-project-governance/RAID-log.md) |

## 5. Approach

1. Prepare synthetic data (done: [synthetic dataset](../05-data-and-analytics/synthetic-data/)).
2. Run each case, recording actual result, pass or fail, evidence and defect ID.
3. Log defects ([defect management](defect-management.md)).
4. Update the [RTM](../02-business-analysis/requirements-traceability-matrix.md) status and test result columns.
5. Report to stakeholders; record any decision in the [decision log](../07-project-governance/decision-log.md).

## 6. Defect severity

See [defect management](defect-management.md).

## 7. Priorities

| Priority | Scenarios |
|---|---|
| Must Have first | UAT-001 to UAT-004, UAT-006 to UAT-010, UAT-012 |
| Should Have | UAT-005 (voice), UAT-011 (dashboard review) |

## 8. Risks to the UAT

| Risk | Mitigation |
|---|---|
| No access to the real dashboard or telemetry | Run on synthetic data; label the result accordingly |
| Real prices cannot be used publicly | Use synthetic prices; compare with expected values worked out by hand |
| Frozen baseline | Treat defects as change requests |
| Evidence contains sensitive data | Redact before filing; UAT-012 |
