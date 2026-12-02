# Scope and Requirements Traceability

## Source confidence

This is a source-informed, provisional baseline. The initial public-repository inspection found only `README.md`; backend and frontend source were subsequently pushed at commit `6c807fa`. The suite is anchored to that published source and to the product rules in the user's request. The supplied Vercel URL returned `404: NOT_FOUND`; it remains unverified whether that deployment corresponds to `6c807fa`. Confirm the target deployment and approved behavior before treating the suite as an execution baseline.

## Requirement catalogue

| Requirement ID | Requirement / rule | Source basis | Scenario IDs | Test cases |
|---|---|---|---|---|
| REQ-DASH-01 | Show employee totals, active/inactive totals, distinct departments, status statistics, and up to five recent employees from stored records. | Commit `6c807fa`: `Dashboard.jsx`, `employees/views.py`; supplied feature brief | SC-DASH-01–03 | TC-001–006 |
| REQ-DIR-01 | List employee number, name, email, phone, department, job title, hire date, status, and view/edit/delete actions. | Commit `6c807fa`: `Employees.jsx`; supplied feature brief | SC-DIR-01 | TC-007–009 |
| REQ-DIR-02 | Search identity/contact/department/job fields; filter by exact department and status; paginate 10 per page. | Commit `6c807fa`: `EmployeeViewSet`, settings, `Employees.jsx` | SC-DIR-02–04 | TC-010–019 |
| REQ-EMP-01 | Create employee with required employee number, names, email, phone, department, title, hire date, and status. | Commit `6c807fa`: model/serializer/form; supplied feature brief | SC-CREATE-01–03 | TC-020–024; TC-031–032 |
| REQ-EMP-02 | Employee number and email are unique; a valid email is required; hire date cannot be future; status is ACTIVE or INACTIVE. | Commit `6c807fa`: model/serializer/form; supplied business rules | SC-VALID-01–02 | TC-025–030 |
| REQ-EMP-03 | Read an individual employee and return 404 for a missing ID. | Commit `6c807fa`: viewset/detail route | SC-DETAIL-01 | TC-033; TC-035–036 |
| REQ-EMP-04 | Update a record without rejecting its own existing unique values; reject duplicates; handle missing IDs. | Commit `6c807fa`: ModelViewSet/serializer | SC-EDIT-01–02 | TC-034; TC-037–042 |
| REQ-EMP-05 | Confirm before delete; cancel preserves record; confirm removes record and refreshes directory. | Commit `6c807fa`: `Employees.jsx`, `EmployeeDetails.jsx` | SC-DELETE-01 | TC-043–045 |
| REQ-UX-01 | Present visible loading, empty, and error states; show success and validation feedback. | Commit `6c807fa`: pages/form/API service | SC-UX-01 | TC-046–048 |
| REQ-UX-02 | Keep layout usable at desktop/tablet/mobile widths. | Commit `6c807fa`: `styles.css`; supplied responsive requirement | SC-RESP-01 | TC-049–050 |

## Local implementation observations and open questions

- The inspected local backend uses Django REST Framework, Django ORM, and SQLite. `Employee` has a unique `employee_number` (max 20) and `email`, required name/phone/department/title/date fields, and ACTIVE/INACTIVE status.
- The local API uses `/api/employees/`, `/api/employees/{id}/`, and `/api/dashboard/stats/`; list pagination is 10 records per page. Search covers employee number, names, email, phone, department, and title. Department filtering is exact.
- The frontend form performs required/email/future-date checks and displays server field errors. The model/serializer supplies server validation and uniqueness checks.
- **Post-create navigation discrepancy:** the supplied feature brief says successful create should refresh the directory. The local frontend instead shows a success toast and navigates to the created employee profile. This is not recorded as a defect because the intended SUT/version and approved behavior are unconfirmed.
- Some business-rule boundaries (leading/trailing whitespace, case sensitivity of email uniqueness, maximum character behavior, future-date timezone) are not explicitly specified. Cases use ordinary valid values and explicit max lengths only; confirm before adding stricter expectations.

All test execution statuses remain `Not Run`.
