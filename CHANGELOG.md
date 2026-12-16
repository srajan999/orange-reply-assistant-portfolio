# Changelog

The product baseline is **v5.11.0 (final)** and is not changed by this repository. This log records changes to the portfolio documentation.

## Portfolio rebuild: 2026-12-16

Documentation-led rebuild around the Portfolio Rebuild Master Blueprint.

### Changed
- Replaced the single README and `docs/` folder with a nine-section information architecture (`01-project-discovery` to `09-portfolio-showcase`).
- Rewrote the README as the project landing page.
- Replaced numbered requirements `BR1` to `BR5` and `FR1` to `FR11` with `BR-001` to `BR-010`, `FR-001` to `FR-030` and `NFR-001` to `NFR-010`. See the migration table in the [FRS](02-business-analysis/functional-requirements.md#8-migration-from-the-earlier-requirement-ids).
- Every requirement now carries a status: Demonstrated, Baseline claim or Proposed.

### Added
- Discovery, stakeholder, scope, charter and problem documents.
- BRD, FRS, NFRs, user stories, acceptance criteria, use cases, RTM and glossary.
- AS-IS, TO-BE, gap analysis, root cause analysis and process improvement.
- Solution overview, capability model, architecture, data flow, integrations, feature documentation and v5.11.0 baseline.
- KPI framework, metric definitions (60-minute activity rule), event taxonomy, data dictionary, data-quality framework, dashboard requirements.
- Synthetic telemetry dataset (10 agents, 30 events) with worked expected results.
- Testing strategy, 12-case UAT plan (planned, not executed), requirements validation, defect management, evidence register.
- RAID log, risk register (R-001 to R-010), prioritisation, change control, communication plan, decision log, lessons learned.
- Benefits realisation, measurement methodology, limitations, future opportunities.
- Portfolio showcase documents and Mermaid diagrams.
- `PORTFOLIO-SAFETY.md` and `PROJECT-OVERVIEW.md`.
- Interactive synthetic-data dashboard (`assets/dashboard-mockups/`) with light, dark and mobile screenshots. Uses the synthetic dataset only; not a production screenshot.
- Rendered PNG and SVG exports of the five Mermaid diagrams in `assets/diagrams/`, embedded in the process, solution and traceability documents.

### Moved
- `src/`, `tests/`, `data/`, `sql/`, `analysis/` and `package.json` moved into `existing-demo/`. The 15 scenario tests still pass.
- `docs/business-rules.md` to `02-business-analysis/`; `docs/ai-layer.md` to `04-solution-design/`; `docs/test-cases.md` to `06-testing-and-validation/automated-test-results.md`.

### Preserved
- All verified findings from the earlier version: the 11-of-38 package check, the observed handling-time comparison with its limitations, the 15 passing tests, the AI-layer gaps.

### Removed
- `docs/requirements.md`, `docs/process-flow.md` and `docs/impact-and-limitations.md`. Their content is carried into the BRD, FRS, process documents and benefits documents.
