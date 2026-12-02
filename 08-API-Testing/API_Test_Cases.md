# StaffHub API Test Cases

## Applicability and limitation

The public StaffHub source at commit `6c807fa` exposes the Django REST Framework routes listed below. The supplied deployment URL and read-only GET requests to its employee-list and dashboard API paths returned HTTP 404; the deployed revision is unverified. These cases and the Postman collection are intended for a local/dev implementation built from the inspected commit. On 2026-12-02, all 20 API cases were exercised against the isolated local API using a temporary direct-HTTP runner; the Postman collection itself was not run. Do not run mutation requests against production.

The source API uses `http://127.0.0.1:8000/api`; list responses are paginated (10/page). Request fields and expected behavior follow the `EmployeeSerializer`, `EmployeeViewSet`, and dashboard view in commit `6c807fa`.

## API case list

| API ID | Method / endpoint | Purpose | Expected result | Status |
|---|---|---|---|---|
| API-001 | GET `/employees/` | List employees | 200; JSON pagination keys `count`, `next`, `previous`, `results` | Passed |
| API-002 | GET `/employees/?search=<term>` | Search records | 200; matching record appears in `results` | Passed |
| API-003 | GET `/employees/?department=<exact>` | Exact department filter | 200; every returned row has requested department | Passed |
| API-004 | GET `/employees/?employment_status=ACTIVE` | Status filter | 200; all returned statuses are ACTIVE | Passed |
| API-005 | GET `/employees/?page=2` | Pagination | 200; next/previous links/count and page results are consistent | Passed |
| API-006 | POST `/employees/` | Create valid employee | 201; response contains ID and submitted employee fields | Passed |
| API-007 | POST `/employees/` | Missing required field | 400; JSON field error identifies missing value | Passed |
| API-008 | POST `/employees/` | Invalid email | 400; `email` validation error | Passed |
| API-009 | POST `/employees/` | Duplicate employee number | 400; `employee_number` error; existing record unchanged | Passed |
| API-010 | POST `/employees/` | Duplicate email | 400; `email` error; existing record unchanged | Passed |
| API-011 | POST `/employees/` | Future hire date | 400; `hire_date` error | Passed |
| API-012 | POST `/employees/` | Unsupported employment status | 400; `employment_status` error | Passed |
| API-013 | GET `/employees/{id}/` | Retrieve existing employee | 200; detail fields present | Passed |
| API-014 | GET `/employees/{missing-id}/` | Retrieve missing employee | 404 | Passed |
| API-015 | PUT `/employees/{id}/` | Full update keeping same unique values | 200; updated fields persist; own email/number accepted | Passed |
| API-016 | PATCH `/employees/{id}/` | Partial update | 200; requested field changes; omitted fields remain unchanged | Passed |
| API-017 | PUT/PATCH `/employees/{id}/` | Update missing employee | 404 | Passed |
| API-018 | DELETE `/employees/{id}/` | Delete disposable employee | 204; subsequent GET returns 404 | Passed |
| API-019 | DELETE `/employees/{missing-id}/` | Delete missing employee | 404 | Passed |
| API-020 | GET `/dashboard/stats/` | Read dashboard aggregation | 200; counts match seeded records and recent list has at most five | Passed |

Detailed preconditions, test data, steps, expected and actual results, priority, and status are in [API_Test_Cases.csv](./API_Test_Cases.csv). Run details are in [Execution_Run_2026-12-02.md](../04-Test-Execution/Execution_Run_2026-12-02.md).

## Postman usage

Import `StaffHub_API.postman_collection.json`. Set `baseUrl` to the local/dev API only. Execute `Create disposable employee` first; it stores the returned ID. The later duplicate, detail, update, and delete requests depend on that record. `Delete disposable employee` is intentionally destructive and should only be used with the isolated record created by this collection.

## API coverage gaps

- Production API host/schema availability is unverified.
- Authentication is not present in the inspected local source; auth tests are out of scope.
- Database concurrency and race-condition behavior are not tested by this manual collection.
- The run used direct HTTP requests rather than Postman; Postman-specific collection behavior remains unverified.
