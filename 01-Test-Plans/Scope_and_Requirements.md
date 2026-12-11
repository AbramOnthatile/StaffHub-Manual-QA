# Scope and Requirements Traceability

## Source confidence

This is a source-informed, provisional baseline. The public repository was inspected at commit `6c807fa`; its README, frontend, backend, and API implementation were available. The local development instance of this commit was inspected at the user-supplied frontend URL and local API. The Vercel deployment and its same-origin employee-list/dashboard API paths returned HTTP 404; its deployed revision is unverified. Confirm the target build and approved behavior before treating the suite as a release baseline.

## Requirement catalogue

| Requirement ID | Requirement / rule | Source basis | Scenario IDs | Test cases |
|---|---|---|---|---|
| REQ-DASH-01 | Show employee totals, active/inactive totals, distinct departments, status statistics, and up to five recent employees from stored records. | Commit `6c807fa`: `Dashboard.jsx`, `employees/views.py`; supplied feature brief | SC-DASH-01–03 | TC-001–006 |
| REQ-DIR-01 | List employee number, name, email, phone, department, job title, hire date, status, and view/edit/delete actions. | Commit `6c807fa`: `Employees.jsx`; supplied feature brief | SC-DIR-01 | TC-007–009 |
| REQ-DIR-02 | Search identity/contact/department/job fields; filter by exact department and status; paginate 10 per page. | Commit `6c807fa`: `EmployeeViewSet`, settings, `Employees.jsx` | SC-DIR-02–04 | TC-010–019 |
| REQ-EMP-01 | Create employee with required employee number, names, email, phone, department, title, and hire date; status supports ACTIVE/INACTIVE and defaults to ACTIVE. | Commit `6c807fa`: model/serializer/form; supplied feature brief | SC-CREATE-01–03 | TC-020–024; TC-031–032 |
| REQ-EMP-02 | Employee number and email are unique; a valid email is required; hire date cannot be future; status is ACTIVE or INACTIVE. | Commit `6c807fa`: model/serializer/form; supplied business rules | SC-VALID-01–02 | TC-025–030 |
| REQ-EMP-03 | Read an individual employee and return 404 for a missing ID. | Commit `6c807fa`: viewset/detail route | SC-DETAIL-01 | TC-033; TC-035–036 |
| REQ-EMP-04 | Update a record without rejecting its own existing unique values; reject duplicates; handle missing IDs. | Commit `6c807fa`: ModelViewSet/serializer | SC-EDIT-01–02 | TC-034; TC-037–042 |
| REQ-EMP-05 | Confirm before delete; cancel preserves record; confirm removes record and refreshes directory. | Commit `6c807fa`: `Employees.jsx`, `EmployeeDetails.jsx` | SC-DELETE-01 | TC-043–045 |
| REQ-UX-01 | Present visible loading, empty, and error states; show success and validation feedback. | Commit `6c807fa`: pages/form/API service | SC-UX-01 | TC-046–048 |
| REQ-UX-02 | Keep layout usable at desktop/tablet/mobile widths. | Commit `6c807fa`: `styles.css`; supplied responsive requirement | SC-RESP-01 | TC-049–050 |

## Local implementation observations and open questions

- The inspected local backend uses Django REST Framework, Django ORM, and SQLite. `Employee` has a unique `employee_number` (max 20) and `email`, required name/phone/department/title/date fields, and ACTIVE/INACTIVE status; the status defaults to ACTIVE.
- The local API uses `/api/employees/`, `/api/employees/{id}/`, and `/api/dashboard/stats/`; list pagination is 10 records per page. Search covers employee number, names, email, phone, department, and title. Department filtering is exact.
- The frontend form performs required/email/future-date checks and displays server field errors. The model/serializer supplies server validation and uniqueness checks.
- Local UI inspection showed the directory search box, department text filter, employment-status selector, Apply filters button, Add employee action, and View/Edit/Delete row actions. The formal local run tested employee-number and name search, search across email/phone/department/title, exact department and both status filters, combined filters, and pagination; those executed cases passed. Responsive breakpoints were not exercised.
- The create form exposes eight required text/date fields plus status (ACTIVE by default), Cancel, and Create employee. Submitting the blank form displayed “This field is required.” for each of the eight text/date fields. A synthetic create displayed a success notification and opened the saved profile; the profile exposed Directory, Edit, and Delete actions and displayed the saved employee fields.
- The edit form prefilled the synthetic record. Saving an updated job title/status while retaining its employee number and email displayed a success notification and updated the profile. The profile Delete action displayed a confirmation naming the employee and number; dismissing it kept the record, while confirming deleted the synthetic record and returned to the empty directory.
- A direct request for a nonexistent profile displayed “No Employee matches the given query.” The dashboard was observed with zero totals and its empty/recent-employee messages.
- These exploratory observations preceded the formal runs. All 50 UI cases and 20 API cases were later executed: 49 UI cases and all 20 API cases passed; TC-049 failed on mobile content clipping. No cases remain `Not Run`. All fictional test records were removed, the API was verified at zero employees, and no pre-existing employee was changed. The defect is recorded as DEF-001. See the [execution continuation](../07-Test-Results/Execution_Run_2026-12-02_Continuation.md) and [evidence guide](../07-Test-Results/Evidence_Guide.md).
- **Post-create navigation requirement is unspecified:** the inspected frontend shows a success toast and navigates to the created employee profile. Confirm the expected route with the product owner before treating navigation as an acceptance criterion; this source observation is not a defect.
- Some business-rule boundaries (leading/trailing whitespace, case sensitivity of email uniqueness, maximum character behavior, future-date timezone) are not explicitly specified. Cases use ordinary valid values and explicit max lengths only; confirm before adding stricter expectations.

The 2026-12-02 case-level results are recorded in the execution workbook and `07-Test-Results/Execution_Run_2026-12-02.md`; API results are also recorded in `05-API-Testing/API_Test_Cases.csv`.
