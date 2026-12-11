# Test Environment and Access Record

## Environment inventory

| Environment | Address / source | Observation on 2026-12-02 | Test suitability |
|---|---|---|---|
| Public source | `https://github.com/AbramOnthatile/StaffHub` at commit `6c807fa` | README, React/Vite frontend, Django REST Framework backend, and SQLite configuration are available in source. | Source available; deployed revision not confirmed. |
| Primary local SUT | Frontend `http://127.0.0.1:5173`; directory `http://127.0.0.1:5173/employees` | Reachable from the integrated browser; directory, create form, profile, edit form, search/filter, and empty states were inspected. | Primary target for this test cycle. |
| Local API | `http://127.0.0.1:8000/api`; docs `http://127.0.0.1:8000/api/docs/` | API cases API-001–API-020 passed via direct local HTTP requests on 2026-12-02. Temporary records were removed; final employee count was zero. | Isolated local target; do not point mutation requests at production. |
| Local checkout and database | `%TEMP%\StaffHub-upstream-inspection` | Source commit `6c807fa`; fresh SQLite database at `backend\db.sqlite3`. Exploratory and formal runs used fictional records only; all test records were removed and the final employee count was zero. | Isolated local environment used for inspection and the recorded execution run. |
| User-supplied deployment | `https://staffhub-nine.vercel.app/` | Root page and same-origin employee-list/dashboard GET requests returned HTTP 404. | Deployed UI/API remain unavailable; not used as the primary SUT. |

## Inspected technology (source commit 6c807fa)

- React, Vite, JavaScript, Bootstrap 5, React Router, Axios, React Icons.
- Python, Django, Django REST Framework, `django-filter`, `drf-spectacular`.
- SQLite database at `backend/db.sqlite3`, managed by Django migrations.
- No authentication is implemented in the inspected local source.

The local build is the inspected source revision; this does not verify the currently deployed application.

## Execution environment record

| Attribute | Value |
|---|---|
| Application | StaffHub |
| Environment | Local development |
| Frontend URL | `http://127.0.0.1:5173` |
| Employee directory | `http://127.0.0.1:5173/employees` |
| Inspection date | 2026-12-02 |
| Workstation OS | Windows |
| Browser | VS Code integrated browser; user agent reports Electron 43.8.6 / Chrome 150.0.7871.250. Standalone Edge/Chrome was not tested. |
| Viewport | Not exposed by the integrated browser tool |
| Backend/API | Django 5.2.18, Django REST Framework 3.16.1 at `http://127.0.0.1:8000`; source commit `6c807fa` |
| Runtime | Python 3.13.14; Node.js 24.21.0 |
| Database | SQLite at `%TEMP%\StaffHub-upstream-inspection\backend\db.sqlite3`; employee count zero after cleanup |
| Tester / method | AI-assisted execution: VS Code integrated browser for UI cases; temporary Python standard-library HTTP runner for API cases |

## Exploratory UI observations (not formal test execution)

- The directory displayed the search field, department input, employment-status selector, Apply filters button, Add employee action, and—when a row existed—View, Edit, and Delete actions. With no records it displayed “No employees found” and an Add employee link.
- The create form showed required employee number, first/last name, email, phone, department, job title, and hire date fields. Status defaulted to ACTIVE and offered ACTIVE/INACTIVE. Blank submission displayed “This field is required.” for each of the eight required text/date fields.
- A single fictional record (`QA-LOCAL-001`, Avery Example, `qa.avery.local001@example.com`) was created through the UI and then removed. Create showed a success notification and opened the saved profile. The profile showed the saved fields and Directory/Edit/Delete actions.
- The edit form prefilled the synthetic record. Updating its job title and status while retaining its employee number/email showed an update success notification and updated profile values.
- Search by employee number returned the record. A combined first-name, department, and ACTIVE filter returned it; selecting INACTIVE returned no match before the edit and returned it after the status was changed to INACTIVE. The no-match message was “Try adjusting your search or filters.”
- The profile delete confirmation named the employee and employee number and warned that deletion cannot be undone. Dismissing it left the profile available; confirming it showed a success notification and returned to the empty directory. Final API count was zero.
- A nonexistent profile route displayed “No Employee matches the given query.” The empty dashboard showed zero employee/active/inactive/department totals and the no-employees/recent-statistics messages.
- These earlier exploratory checks are separate from the formal case results below. Four genuine exploratory screenshots are in `07-Test-Results/evidence/`; they are not evidence for a formal case pass. Seven additional screenshots were captured after the initial run as supplemental illustrations. Twenty-two more screenshots were captured during the continuation run. See the [evidence guide](../07-Test-Results/Evidence_Guide.md).

## Initial formal local execution — 2026-12-02

- **Initial segment result (historical):** 28/50 UI cases passed; the other 22 were Not Run at that point. API-001–API-020 passed (20/20). The continuation report records final case status.
- **Target:** local application built from source commit `6c807fa`; frontend `http://127.0.0.1:5173`, API `http://127.0.0.1:8000/api`.
- **UI method:** VS Code integrated Chromium browser. Standalone Edge/Chrome and viewport-specific behavior were not tested.
- **API method:** temporary Python standard-library HTTP runner; the Postman collection was not executed.
- **Data safety:** the database was checked empty before test setup. Only generated fictional records were created. The run removed its own records and verified the final employee count was zero.
- **Evidence:** this initial segment is documented in [Execution_Run_2026-12-02.md](../07-Test-Results/Execution_Run_2026-12-02.md). Seven supplemental images were captured afterward for selected passed cases.
- **Defects:** none confirmed during this initial segment.

## Continued local execution — 2026-12-02

- **Final result:** 49/50 UI cases passed; TC-049 failed. All 20 API cases passed. No cases remain Not Run.
- **Evidence:** [Execution_Run_2026-12-02_Continuation.md](../07-Test-Results/Execution_Run_2026-12-02_Continuation.md) records the continued results. The [evidence guide](../07-Test-Results/Evidence_Guide.md) indexes 22 continuation screenshots plus two TC-050 dashboard follow-up captures.
- **Defect:** DEF-001 records clipped content at 390 × 844; the local database was empty after cleanup.

## Remaining execution

1. Retest TC-049 and DEF-001 after the responsive layout is corrected.
2. Verify the intended source revision and repeat browser certification in standalone Edge/Chrome if those are target browsers.
3. Re-test the deployed application only after its 404 is resolved and its revision is confirmed.
4. Run the Postman collection separately if Postman-specific collection validation is required.
