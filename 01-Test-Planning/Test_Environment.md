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
- These earlier exploratory checks are separate from the formal case results below. Four genuine screenshots of exploratory states are in `06-Test-Evidence/evidence/`; they are not evidence for a formal case pass.

## Formal local execution — 2026-12-02

- **Result:** 28/50 UI cases passed; 22 UI cases remain Not Run. API-001–API-020 passed (20/20).
- **Target:** local application built from source commit `6c807fa`; frontend `http://127.0.0.1:5173`, API `http://127.0.0.1:8000/api`.
- **UI method:** VS Code integrated Chromium browser. Standalone Edge/Chrome and viewport-specific behavior were not tested.
- **API method:** temporary Python standard-library HTTP runner; the Postman collection was not executed.
- **Data safety:** the database was checked empty before test setup. Only generated fictional records were created. The run removed its own records and verified the final employee count was zero.
- **Evidence:** detailed actual results are in [Execution_Run_2026-12-02.md](../04-Test-Execution/Execution_Run_2026-12-02.md). No screenshots were captured specifically for this run; existing screenshots in `../06-Test-Evidence/evidence/` remain exploratory.
- **Defects:** none confirmed in executed cases; the defect log remains empty.

## Remaining execution

1. Execute the 22 remaining UI cases in the isolated local environment and keep them `Not Run` until completed.
2. Verify the intended source revision and repeat browser certification in standalone Edge/Chrome if those are target browsers.
3. Re-test the deployed application only after its 404 is resolved and its revision is confirmed.
4. Run the Postman collection separately if Postman-specific collection validation is required.
