# StaffHub Test Execution Run — 2026-12-02

## Run details

- **Target:** Local StaffHub built from inspected source commit `6c807fa`
- **Frontend:** `http://127.0.0.1:5173`
- **API:** `http://127.0.0.1:8000/api`
- **Database:** Isolated SQLite database; confirmed empty before setup and after cleanup
- **UI method:** AI-assisted Playwright interactions in VS Code integrated Chromium (reported Chrome 150.0.7871.250)
- **API method:** Temporary Python standard-library HTTP runner; Postman collection not executed
- **Test data:** Fictional records created for this run only and removed after testing
- **Production:** Not tested; supplied Vercel URL returned `404: NOT_FOUND`
- **Evidence:** This run log records observed outcomes. No screenshots were captured specifically for this run; the four screenshots in `06-Test-Evidence/evidence/` remain exploratory.

## Results

| Test set | Planned | Passed | Failed | Not Run |
|---|---:|---:|---:|---:|
| UI / functional | 50 | 28 | 0 | 22 |
| API | 20 | 20 | 0 | 0 |
| **Total** | **70** | **48** | **0** | **22** |

No defects were confirmed in the executed cases. The defect log remains empty. Passing these selected cases does not establish that the unexecuted cases or deployed application work correctly.

During TC-020 setup, an initial employee number exceeded the source model's 20-character limit and was rejected with a field validation message. The test data was shortened before the valid create; this setup correction was not counted as TC-030, which remains Not Run.

## UI test results

| Case | Result | Observed actual result |
|---|---|---|
| TC-001 | Passed | With no employees, dashboard showed total, active, inactive, and department counts of zero and the empty state. |
| TC-002 | Passed | With 11 seeded records, dashboard showed 11 total, 8 active, and 3 inactive. |
| TC-003 | Passed | Dashboard department count was 5 for 5 distinct seeded departments. |
| TC-004 | Passed | Dashboard showed the five most recent seeded employees in descending creation-time order. |
| TC-005 | Passed | Dashboard's empty-state add action opened `/employees/new`. |
| TC-007 | Passed | Directory row showed employee number, name, email, phone, department, title, hire date, status, and View/Edit/Delete actions. |
| TC-008 | Passed | Active and inactive records displayed the matching status labels in filtered results. |
| TC-009 | Passed | The target row's View and Edit actions opened that employee's profile and prefilled edit form. |
| TC-010 | Passed | Searching the target employee-number substring returned the target and excluded nonmatching records. |
| TC-011 | Passed | Searching the target's distinctive name returned that employee only. |
| TC-012 | Passed | Searches by the target's email, phone, department, and title each returned a matching record. |
| TC-013 | Passed | An unmatched search showed “No employees found”; clearing it restored the directory results. |
| TC-014 | Passed | Department filter returned only the two Quality Assurance records; other departments were excluded. |
| TC-015 | Passed | Active filter returned 8 Active rows; Inactive filter returned 3 Inactive rows. |
| TC-016 | Passed | Combined search, department, and status filters returned only the matching active Quality Assurance record. |
| TC-017 | Passed | Directory showed 10 rows on page 1 of 11 and enabled Next. |
| TC-018 | Passed | Next opened page 2 with one row; Previous returned to page 1 with 10 rows. |
| TC-019 | Passed | Applying a search from page 2 reset pagination to page 1 and showed the matching row. |
| TC-020 | Passed | Valid fictional employee was created; success notification appeared and the profile opened. |
| TC-021 | Passed | Reloading the created employee profile retained the saved record. |
| TC-023 | Passed | Blank submission showed required-field errors for all eight required text/date fields; status defaulted to Active. |
| TC-033 | Passed | Employee profile showed the saved identity, contact, department, title, hire date, and status fields. |
| TC-034 | Passed | Edit form prefilled all employee fields, including the current Active status. |
| TC-037 | Passed | Updating the job title succeeded and the profile displayed the new value. |
| TC-038 | Passed | Update succeeded while retaining the employee's existing employee number and email. |
| TC-043 | Passed | Dismissing the delete confirmation left the employee profile intact. |
| TC-044 | Passed | Confirming deletion removed the synthetic record and returned to the empty directory. |
| TC-046 | Passed | Empty directory displayed “No employees found” and the add-employee prompt after cleanup. |

All other UI cases remain **Not Run**. In particular, remaining validation boundaries, backend outage/error states, and responsive checks were not included in this run.

## API test results

| Case | Result | Observed actual result |
|---|---|---|
| API-001 | Passed | GET list returned HTTP 200, pagination keys, and count 11. |
| API-002 | Passed | Search returned HTTP 200 and exactly one matching employee. |
| API-003 | Passed | Department filter returned HTTP 200 and six exact Quality Assurance matches. |
| API-004 | Passed | Active filter returned HTTP 200 and seven ACTIVE records only. |
| API-005 | Passed | Page 2 returned HTTP 200, one result, and consistent pagination links for 11 records. |
| API-006 | Passed | Valid employee creation returned HTTP 201 and an ID. |
| API-007 | Passed | Missing phone number returned HTTP 400 with a `phone_number` error. |
| API-008 | Passed | Malformed email returned HTTP 400 with an `email` error. |
| API-009 | Passed | Duplicate employee number returned HTTP 400 with an `employee_number` error. |
| API-010 | Passed | Duplicate email returned HTTP 400 with an `email` error. |
| API-011 | Passed | Future hire date returned HTTP 400 with a `hire_date` error. |
| API-012 | Passed | Unsupported status returned HTTP 400 with an `employment_status` error. |
| API-013 | Passed | GET of the created employee returned HTTP 200 and saved fields. |
| API-014 | Passed | GET of a missing employee returned HTTP 404. |
| API-015 | Passed | Full update returned HTTP 200 while retaining the record's own unique values. |
| API-016 | Passed | PATCH returned HTTP 200; read-back confirmed changed title and unchanged omitted fields. |
| API-017 | Passed | PUT and PATCH for a missing employee both returned HTTP 404. |
| API-018 | Passed | Delete returned HTTP 204; subsequent GET returned HTTP 404. |
| API-019 | Passed | Delete of a missing employee returned HTTP 404. |
| API-020 | Passed | Dashboard API returned HTTP 200; totals were 11/7/4, two departments, and five recent records. |

API-006 through API-020 used disposable test data. The runner removed its created records, including cleanup of any remaining seed records. The API was then checked and reported zero employees.
