# StaffHub Manual Test Plan

## 1. Purpose

Define a traceable, repeatable manual functional test effort for StaffHub's employee directory and dashboard. This is a plan, not a test completion report.

## 2. System under test (SUT)

The user supplied `https://staffhub-nine.vercel.app/` and `https://github.com/AbramOnthatile/StaffHub`.

Inspection on 2026-12-02 found the GitHub repository contains only `README.md` (`# StaffHub`) and the deployed URL displays Vercel `404: NOT_FOUND`. The local StaffHub workspace separately contains a React/Vite client and Django REST Framework API using SQLite; these files are untracked in the application repo. The link between those local files and the remote/deployed SUT is unverified.

Accordingly, case design is based on the locally inspected implementation plus the employee-management requirements supplied by the user. It is provisional until the owner confirms the source/version and provides a reachable non-production environment.

## 3. Objectives

- Exercise dashboard, employee listing, search/filter/pagination, employee creation, profile view, editing, and deletion.
- Check form/backend validation and observable request errors.
- Confirm expected status codes and JSON shapes for the locally inspected API.
- Record only observed outcomes; preserve all unexecuted tests as `Not Run`.
- Capture evidence without exposing real employee data or changing production records.

## 4. Scope

### In scope

- Dashboard summary values, recent employees, and empty/loading/error states.
- Employee directory fields, sorting/pagination behavior, search and department/status filters.
- Employee create/read/update/delete flows and confirmation/cancel behavior.
- Required fields, email format/uniqueness, employee-number uniqueness, date constraints, status values, and boundary lengths where supported by source.
- Responsive presentation at desktop, tablet, and mobile widths.
- Local-source API CRUD, filtering, validation, pagination, missing IDs, and dashboard stats.

### Out of scope

- Authentication/authorization, because the inspected local app has no user-facing authentication.
- Payroll, attendance, recruitment, and other unrequested modules.
- Production API mutation or deletion, since no safe production test account/data is established.
- Security, performance, compatibility certification, accessibility conformance, and database recovery testing beyond observations directly relevant to these cases.
- Any assertion that local untracked code is what the deployed site runs.

## 5. Entry criteria

- Owner confirms the intended source revision and that the local source is representative of the SUT.
- A reachable, isolated QA environment is available with permission to create and delete synthetic test records.
- Test browser/device and API base URL are recorded.
- Test data has unique identifiers and can be safely cleaned up.

The deployed URL availability entry criterion was not met at the time of inspection.

## 6. Exit criteria

- Each in-scope case has an execution status and, when run, tester/date/actual result/evidence.
- All failures have reproducible steps and are entered in the defect log only after confirmation.
- No unresolved blocker is represented as a pass.
- Summary counts reconcile with the execution workbook.

## 7. Test data and safety

Use synthetic names and reserved example email domains (for example, `example.com`). Generate a unique employee number per execution. Run create/update/delete cases only against a local or explicitly designated QA database. Verify deletion targets only the test record. Do not use real staff data or the production URL for mutating API calls.

## 8. Deliverables

- Test strategy, scope/requirements traceability, environment/access notes.
- Scenario inventory and 48 detailed planned manual cases.
- Excel execution workbook with dropdowns, filters, formulas, and conditional formatting.
- Empty defect log, report template, and evidence capture guide.
- Source-informed API cases and a Postman collection for local/dev use.
- Current test summary that explicitly reports the deployment blocker and no executed functional cases.

## 9. Risks and assumptions

| Risk/assumption | Impact / response |
|---|---|
| Public source repository exposes no implementation | Local code is untracked; confirm it is authoritative before finalizing requirements or claiming traceability. |
| Supplied production URL returns 404 | Feature testing cannot proceed; request a working deployment or use a controlled local build. |
| API details in this pack come from local files, not a published backend | Do not treat the collection as proof of production API availability. |
| Product requirements and observed local UI differ on post-create navigation | Local UI navigates to the profile after create; confirm whether that is the intended behavior. |
| No user-reported smoke feedback was supplied | Keep preliminary-feedback record empty except for this fact. |
| Destructive tests may affect employee data | Restrict them to isolated synthetic test data and verify the target before deletion. |

## 10. Current status

Planning artifacts are prepared. **Functional test execution: Not Run.** The supplied deployment URL was observed returning a Vercel 404; this is recorded as an environment blocker, not as a confirmed application defect.
