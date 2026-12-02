# StaffHub API Test Cases

## Applicability and limitation

The backend source was pushed to the public StaffHub repository at commit `6c807fa`; the supplied deployed URL still returns Vercel 404 and the deployed revision is unverified. The source exposes Django REST Framework routes listed below. These cases and the Postman collection are intended for a local/dev implementation built from that commit. **No API collection request has been executed for this QA task.** Do not run mutation requests against production.

The source API uses `http://127.0.0.1:8000/api`; list responses are paginated (10/page). Request fields and expected behavior follow the `EmployeeSerializer`, `EmployeeViewSet`, and dashboard view in commit `6c807fa`.

## API case list

| API ID | Method / endpoint | Purpose | Expected result | Status |
|---|---|---|---|---|
| API-001 | GET `/employees/` | List employees | 200; JSON pagination keys `count`, `next`, `previous`, `results` | Not Run |
| API-002 | GET `/employees/?search=<term>` | Search records | 200; matching record appears in `results` | Not Run |
| API-003 | GET `/employees/?department=<exact>` | Exact department filter | 200; every returned row has requested department | Not Run |
| API-004 | GET `/employees/?employment_status=ACTIVE` | Status filter | 200; all returned statuses are ACTIVE | Not Run |
| API-005 | GET `/employees/?page=2` | Pagination | 200; next/previous links/count and page results are consistent | Not Run |
| API-006 | POST `/employees/` | Create valid employee | 201; response contains ID and submitted employee fields | Not Run |
| API-007 | POST `/employees/` | Missing required field | 400; JSON field error identifies missing value | Not Run |
| API-008 | POST `/employees/` | Invalid email | 400; `email` validation error | Not Run |
| API-009 | POST `/employees/` | Duplicate employee number | 400; `employee_number` error; existing record unchanged | Not Run |
| API-010 | POST `/employees/` | Duplicate email | 400; `email` error; existing record unchanged | Not Run |
| API-011 | POST `/employees/` | Future hire date | 400; `hire_date` error | Not Run |
| API-012 | POST `/employees/` | Unsupported employment status | 400; `employment_status` error | Not Run |
| API-013 | GET `/employees/{id}/` | Retrieve existing employee | 200; detail fields present | Not Run |
| API-014 | GET `/employees/{missing-id}/` | Retrieve missing employee | 404 | Not Run |
| API-015 | PUT `/employees/{id}/` | Full update keeping same unique values | 200; updated fields persist; own email/number accepted | Not Run |
| API-016 | PATCH `/employees/{id}/` | Partial update | 200; requested field changes; omitted fields remain unchanged | Not Run |
| API-017 | PUT/PATCH `/employees/{id}/` | Update missing employee | 404 | Not Run |
| API-018 | DELETE `/employees/{id}/` | Delete disposable employee | 204; subsequent GET returns 404 | Not Run |
| API-019 | DELETE `/employees/{missing-id}/` | Delete missing employee | 404 | Not Run |
| API-020 | GET `/dashboard/stats/` | Read dashboard aggregation | 200; counts match seeded records and recent list has at most five | Not Run |

Detailed preconditions, test data, steps, expected result, blank actual-result, priority, and status columns are in [API_Test_Cases.csv](./API_Test_Cases.csv). These are expected results, not observed results.

## Postman usage

Import `StaffHub_API.postman_collection.json`. Set `baseUrl` to the local/dev API only. Execute `Create disposable employee` first; it stores the returned ID. The later duplicate, detail, update, and delete requests depend on that record. `Delete disposable employee` is intentionally destructive and should only be used with the isolated record created by this collection.

## API coverage gaps

- Production API host/schema availability is unverified.
- Authentication is not present in the inspected local source; auth tests are out of scope.
- Database concurrency and race-condition behavior are not tested by this manual collection.
- No API pass/fail result is claimed.
