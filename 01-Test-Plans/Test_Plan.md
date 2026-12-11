# StaffHub Manual Test Plan

## 1. Purpose

Define a traceable, repeatable manual functional test effort for StaffHub's employee directory and dashboard. This is a plan, not a test completion report.

## 2. System under test (SUT)

The user supplied `https://staffhub-nine.vercel.app/`, the public source repository, and then designated the local development instance as the primary SUT.

The public source was inspected on 2026-12-02 at commit `6c807fa`, which includes the README, React/Vite frontend, and Django REST Framework/SQLite backend. The supplied deployment URL and same-origin API paths returned HTTP 404. A local development instance of commit `6c807fa` was available at `http://127.0.0.1:5173` with API base `http://127.0.0.1:8000/api`; its isolated SQLite database was empty at the end of exploratory inspection. Case design is based on the published source, observed local UI, and requirements supplied by the user. The deployed revision remains unverified.

On 2026-12-02, all 50 UI cases and all 20 API cases were executed against the local instance. Forty-nine UI cases and all API cases passed; TC-049 failed on mobile layout clipping. See the [initial execution report](../07-Test-Results/Execution_Run_2026-12-02.md) and [continuation report](../07-Test-Results/Execution_Run_2026-12-02_Continuation.md). No cases remain `Not Run`. Exploratory observations are separately identified in `Test_Environment.md`.

## 3. Objectives

- Exercise dashboard, employee listing, search/filter/pagination, employee creation, profile view, editing, and deletion.
- Check form/backend validation and observable request errors.
- Confirm expected status codes and JSON shapes for the API in source commit `6c807fa`.
- Record only observed outcomes; preserve all unexecuted tests as `Not Run`.
- Capture evidence without exposing real employee data or changing production records.

## 4. Scope

### In scope

- Dashboard summary values, recent employees, and empty/loading/error states.
- Employee directory fields, sorting/pagination behavior, search and department/status filters.
- Employee create/read/update/delete flows and confirmation/cancel behavior.
- Required fields, email format/uniqueness, employee-number uniqueness, date constraints, status values, and boundary lengths where supported by source.
- Responsive presentation at desktop, tablet, and mobile widths.
- Source-commit API CRUD, filtering, validation, pagination, missing IDs, and dashboard stats.

### Out of scope

- Authentication/authorization, because the inspected local app has no user-facing authentication.
- Payroll, attendance, recruitment, and other unrequested modules.
- Production API mutation or deletion, since no safe production test account/data is established.
- Security, performance, compatibility certification, accessibility conformance, and database recovery testing beyond observations directly relevant to these cases.
- Any assertion that the deployed site runs source commit `6c807fa` without confirming its deployed revision.

## 5. Entry criteria

- Owner confirms the intended local source revision; the current local build uses commit `6c807fa`.
- A reachable, isolated QA environment with a disposable database is available; confirm its contents before each data-changing run.
- Target browser/device and API base URL are recorded; use standalone Edge or Chrome for formal browser certification if required.
- Test data has unique identifiers and can be safely cleaned up.

The local environment is available and was used for exploratory inspection. The public deployment remains unavailable and is not the primary target for this test cycle.

## 6. Exit criteria

- Each in-scope case has an execution status and, when run, tester/date/actual result/evidence.
- All failures have reproducible steps and are entered in the defect log only after confirmation.
- No unresolved blocker is represented as a pass.
- Summary counts reconcile with the execution workbook.

## 7. Test data and safety

Use synthetic names and reserved example email domains (for example, `example.com`). Generate a unique employee number per execution. Run create/update/delete cases only against a local or explicitly designated QA database. Verify deletion targets only the test record. Do not use real staff data or the production URL for mutating API calls.

## 8. Deliverables

- Test strategy, scope/requirements traceability, environment/access notes.
- Scenario inventory and 50 detailed planned manual cases.
- Excel execution workbook with dropdowns, filters, formulas, and conditional formatting.
- Defect log with confirmed DEF-001, report template, and evidence capture guide.
- Source-informed API cases and a Postman collection for local/dev use.
- Current test summary that distinguishes local exploratory inspection from formal test-case execution.

## 9. Risks and assumptions

| Risk/assumption | Impact / response |
|---|---|
| Deployed revision is unknown | Confirm the Vercel deployment corresponds to source commit `6c807fa` before treating source-based expectations as the deployed contract. |
| Supplied production URL returns 404 | Deployed behavior cannot be assessed; use the confirmed local build for this cycle. |
| API details in this pack are from commit `6c807fa`, not a verified production API | Do not treat the collection as proof of production API availability. |
| Post-create navigation requirement is unspecified | Source code navigates to the created profile; confirm the expected route with the product owner before treating it as an acceptance criterion. |
| No user-reported smoke feedback was supplied | Keep preliminary-feedback record empty except for this fact. |
| Destructive tests may affect employee data | Restrict them to isolated synthetic test data and verify the target before deletion. |

## 10. Current status

Planning artifacts are prepared. Formal local execution was recorded on 2026-12-02: 49 of 50 UI cases passed, TC-049 failed, and all 20 API cases passed. See the [initial run](../07-Test-Results/Execution_Run_2026-12-02.md), [continuation report](../07-Test-Results/Execution_Run_2026-12-02_Continuation.md), and [final summary](../08-Final-QA-Project/Test_Summary_Report.md). The earlier exploratory checks are documented in `Test_Environment.md` and remain distinct from formal case results. The supplied deployment URL's Vercel 404 remains an access limitation, not a confirmed application defect.
