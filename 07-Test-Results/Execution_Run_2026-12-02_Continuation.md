# StaffHub Test Execution — Continued Run — 2026-12-02

## Run details

- **Run segment:** Follow-up to the initial run recorded in [Execution_Run_2026-12-02.md](./Execution_Run_2026-12-02.md).
- **Target:** Local StaffHub source commit `6c807fa`; frontend `http://127.0.0.1:5173`, API `http://127.0.0.1:8000/api`.
- **Browser:** VS Code integrated Chromium, reported Chrome 150.0.7871.250.
- **Viewport checks:** Mobile 390 × 844; tablet 768 × 1024; desktop 1280 × 900.
- **Methods:** Browser UI checks with Playwright and local HTTP API requests. Network-failure and delayed-loading states were simulated with browser request routing; the local backend process was not stopped.
- **Form submission note:** The browser's native `form.requestSubmit()` triggered form validation and React submit handlers where Playwright mouse clicks could not stabilize on the submit button. This exercised the browser form path but did not certify mouse-click behavior for those buttons.
- **Data safety:** Only fictional QA records were used. Temporary API fixtures, the profile-delete case record, and the TC-050 follow-up fixture were individually cleaned up. Final API employee count was zero.
- **API response evidence:** [API_Supplemental_Results_2026-12-02.json](../06-Test-Evidence/evidence/API_Supplemental_Results_2026-12-02.json) contains the captured request/response outcomes and cleanup verification for API checks.

## Continued-run results

| Case | Result | Observed actual result | Evidence |
|---|---|---|---|
| TC-006 | Passed | Aborted dashboard request displayed “Could not connect to StaffHub. Check that the backend is running.” without false zero totals. A delayed request displayed “Loading dashboard data...” until completion. | [Error](../06-Test-Evidence/evidence/TC-006_Dashboard-API-Failure_2026-12-02_1.png), [loading](../06-Test-Evidence/evidence/TC-006_Dashboard-Loading_2026-12-02_1.png) |
| TC-022 | Passed | Created synthetic employee `QA-MORE-001` with Inactive status; profile displayed Inactive. | [Profile](../06-Test-Evidence/evidence/TC-022_Employee-Inactive-Today-Hire-Date_2026-12-02_1.png) |
| TC-024 | Passed | `not-an-email` was rejected with “Enter a valid email address.” No record was created. | [Validation](../06-Test-Evidence/evidence/TC-024_Invalid-Email_2026-12-02_1.png) |
| TC-025 | Passed | Duplicate employee number returned HTTP 400; the form showed the employee-number-specific message and retained entered values. | [Validation](../06-Test-Evidence/evidence/TC-025_Duplicate-Employee-Number_2026-12-02_1.png) |
| TC-026 | Passed | Duplicate email returned HTTP 400; the form showed the email-specific message and retained entered values. | [Validation](../06-Test-Evidence/evidence/TC-026_Duplicate-Email_2026-12-02_1.png) |
| TC-027 | Passed | Tomorrow’s hire date (`2026-12-03`) was rejected with “Hire date cannot be in the future.” No record was created. | [Validation](../06-Test-Evidence/evidence/TC-027_Future-Hire-Date_2026-12-02_1.png) |
| TC-028 | Passed | Today’s hire date (`2026-12-02`) was accepted and displayed on the saved employee profile. | [Saved profile](../06-Test-Evidence/evidence/TC-022_Employee-Inactive-Today-Hire-Date_2026-12-02_1.png) |
| TC-029 | Passed | POST with unsupported status `SUSPENDED` returned HTTP 400 with an `employment_status` error; no record was persisted. | [API response evidence](../06-Test-Evidence/evidence/API_Supplemental_Results_2026-12-02.json) |
| TC-030 | Passed | A 20-character employee number was accepted (HTTP 201); a 21-character value was rejected (HTTP 400, `employee_number`). The accepted temporary record was deleted and its detail returned 404. | [API response evidence](../06-Test-Evidence/evidence/API_Supplemental_Results_2026-12-02.json) |
| TC-031 | Passed | The duplicate-number response displayed both an overall request alert and a field-specific employee-number message; the create form remained available for correction. | [Validation](../06-Test-Evidence/evidence/TC-025_Duplicate-Employee-Number_2026-12-02_1.png) |
| TC-032 | Passed | A locally aborted create request showed “Could not connect to StaffHub. Check that the backend is running.” The form remained open and showed no success state. | [Connection error](../06-Test-Evidence/evidence/TC-032_Create-API-Failure_2026-12-02_1.png) |
| TC-035 | Passed | Requesting employee ID `999999` returned HTTP 404; the UI displayed “No Employee matches the given query.” | [Missing employee](../06-Test-Evidence/evidence/TC-035_Missing-Employee_2026-12-02_1.png) |
| TC-036 | Passed | The Directory link returned from the employee profile to `/employees`, where the synthetic employee row was visible. | [Directory](../06-Test-Evidence/evidence/TC-036_Return-To-Directory_2026-12-02_1.png) |
| TC-039 | Passed | Duplicate email and employee-number updates each returned HTTP 400 with field-specific UI messages. Separate API read-backs confirmed both records retained their original unique values and job titles. | [Email](../06-Test-Evidence/evidence/TC-039_Duplicate-Email-On-Edit_2026-12-02_1.png), [employee number](../06-Test-Evidence/evidence/TC-039_Duplicate-Number-On-Edit_2026-12-02_1.png), [API response evidence](../06-Test-Evidence/evidence/API_Supplemental_Results_2026-12-02.json) |
| TC-040 | Passed | Edit form rejected tomorrow’s hire date with “Hire date cannot be in the future.” API read-back confirmed the saved date remained `2026-12-02`. | [Edit validation](../06-Test-Evidence/evidence/TC-040_Future-Hire-Date-Edit_2026-12-02_1.png) |
| TC-041 | Passed | PATCH changed only the job title (HTTP 200); read-back confirmed omitted fields remained unchanged. The synthetic record’s original title was restored afterward. | [API response evidence](../06-Test-Evidence/evidence/API_Supplemental_Results_2026-12-02.json) |
| TC-042 | Passed | PUT and PATCH to missing employee ID `999998` each returned HTTP 404; neither created a record. | [API response evidence](../06-Test-Evidence/evidence/API_Supplemental_Results_2026-12-02.json) |
| TC-045 | Passed | Profile deletion confirmation named the intended synthetic employee; confirmation returned to the directory, displayed success feedback, and the deleted record’s API detail returned 404. | [Directory after deletion](../06-Test-Evidence/evidence/TC-045_Profile-Delete-Directory_2026-12-02_1.png) |
| TC-047 | Passed | With the employee-list response delayed by 2.5 seconds, “Loading employees...” was visible before the response completed. | [Loading state](../06-Test-Evidence/evidence/TC-047_Directory-Loading-State_2026-12-02_1.png) |
| TC-048 | Passed | An aborted employee-list request displayed “Could not connect to StaffHub. Check that the backend is running.” The page did not show the empty-directory state. | [Connection error](../06-Test-Evidence/evidence/TC-048_Directory-API-Failure_2026-12-02_1.png) |
| TC-049 | **Failed** | At 390 × 844, the 250-pixel sidebar left a narrow main area. Dashboard headings, directory controls, form fields, and profile content were visibly clipped beyond the viewport; the page itself did not provide horizontal scrolling to reach them. | [Dashboard](../06-Test-Evidence/evidence/TC-049_Mobile-Dashboard_2026-12-02_1.png), [directory](../06-Test-Evidence/evidence/TC-049_Mobile-Directory_2026-12-02_1.png), [create form](../06-Test-Evidence/evidence/TC-049_Mobile-Create-Form_2026-12-02_1.png), [profile](../06-Test-Evidence/evidence/TC-049_Mobile-Profile_2026-12-02_1.png) |
| TC-050 | Passed | At 768 × 1024, dashboard metric labels and values were visible with no page-level horizontal overflow. The recent table was contained in a 464px `overflow-x:auto` parent (680px content); scrolling exposed the employee action. Directory search/filter and Add/View/Edit/Delete controls were visible; its 950px table used contained scrolling. At 1366 × 768, dashboard metrics, employee row, navigation, and directory action controls remained visible with no page-level horizontal overflow; the table fit. Single-record pagination showed Page 1 with Previous/Next disabled. | [Tablet dashboard](../06-Test-Evidence/evidence/TC-050_Tablet-Dashboard_2026-12-02_1.png), [tablet directory](../06-Test-Evidence/evidence/TC-050_Tablet-Directory_2026-12-02_1.png), [desktop dashboard](../06-Test-Evidence/evidence/TC-050_Desktop-Dashboard_2026-12-02_1.png), [desktop directory](../06-Test-Evidence/evidence/TC-050_Desktop-Directory_2026-12-02_1.png) |

## Final status after continuation

| Test set | Planned | Passed | Failed | Not Run |
|---|---:|---:|---:|---:|
| UI / functional | 50 | 49 | 1 | 0 |
| API | 20 | 20 | 0 | 0 |
| **Total** | **70** | **69** | **1** | **0** |

The mobile layout failure is recorded as **DEF-001** in the defect log. The supplied Vercel deployment remains unavailable (404); no deployed tests were performed. The Postman collection was not executed.
