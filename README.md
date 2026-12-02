# StaffHub Manual QA Portfolio

Manual QA portfolio materials for the StaffHub employee-management application. The suite is designed for repeatable functional testing and traceability; it does **not** claim that the application passed testing.

## Inspection status and important limitation

Inspected on 2026-12-02:

- The first inspection of [`AbramOnthatile/StaffHub`](https://github.com/AbramOnthatile/StaffHub) found only a README. The backend and frontend were subsequently committed and pushed as [`6c807fa`](https://github.com/AbramOnthatile/StaffHub/commit/6c807fab448d878a4929ed5e11710d28b7c86735); the public source now exposes the React/Vite client and Django REST Framework/SQLite backend.
- The supplied deployment URL, <https://staffhub-nine.vercel.app/>, returned Vercel `404: NOT_FOUND` during checks before and after the source push. The deployed app's features could not be functionally inspected.
- The cases are based on source at commit `6c807fa` and the requirements supplied by the user. It remains unverified whether the failed deployment corresponds to that source revision.
- Every planned test case is **Not Run**. No defect is asserted. The defect log starts empty.

The functional and API cases are source-informed plans, not test results. Confirm a reachable, isolated test environment before execution. Do not execute data-changing API cases against production.

## Project layout

```text
StaffHub-Manual-QA/
├── README.md
├── 01-Test-Planning/
├── 02-Test-Scenarios/
├── 03-Test-Cases/
├── 04-Test-Execution/
├── 05-Defect-Management/
├── 06-Test-Evidence/
├── 07-Test-Summary/
└── 08-API-Testing/
```

## Documents

| Area | Contents |
|---|---|
| [01 Test Planning](./01-Test-Planning/) | Test plan, test strategy, scope/requirements, environment and source-access record |
| [02 Test Scenarios](./02-Test-Scenarios/Test_Scenarios.csv) | Scenario inventory and case traceability |
| [03 Test Cases](./03-Test-Cases/test-cases.csv) | 50 detailed functional cases; structured source: [JSON](./03-Test-Cases/test-cases.json) |
| [04 Test Execution](./04-Test-Execution/Test_Execution_Workbook.xlsx) | Excel workbook with Test Cases, Test Execution, Execution Summary sheets |
| [04 Preliminary Results](./04-Test-Execution/User_Reported_Preliminary_Results.md) | Separate record for user-reported smoke feedback (none supplied yet) |
| [05 Defect Management](./05-Defect-Management/) | Empty defect log and report template |
| [06 Test Evidence](./06-Test-Evidence/) | Evidence capture guidance and empty evidence folder |
| [07 Test Summary](./07-Test-Summary/Test_Summary_Report.md) | Current execution status, limitations, and exit criteria |
| [08 API Testing](./08-API-Testing/) | Source-informed API cases and a Postman collection for local/dev use only |

## Quick start for local API testing

Use the API collection only after setting up the inspected local backend and confirming that its code is the intended SUT:

1. Follow the backend setup instructions in the local StaffHub README.
2. Start a dedicated local/test database and run migrations.
3. Import `08-API-Testing/StaffHub_API.postman_collection.json` into Postman.
4. Keep `baseUrl` pointed at `http://127.0.0.1:8000/api`; do not change it to a production URL for create/update/delete requests.
5. Execute the collection in order. The create request stores its returned ID for later update/delete requests.
6. Record actual outcomes, tester, date, and evidence in the workbook. Keep unexecuted cases set to **Not Run**.

The collection has not been run as part of this portfolio setup.

## Publishing

The public QA repository already exists at <https://github.com/AbramOnthatile/StaffHub-Manual-QA>. This working copy is intended for that repository. Commit and push only the QA project files; do not include StaffHub application workspace files, employee data, browser profiles, secrets, or fabricated test evidence.

## Contents by intent

- **Planned**: expected results and test data describe intended/source-informed behavior; they are not actual results.
- **Not Run**: no execution result has been entered.
- **Blocked**: the deployed app could not be functionally inspected because its URL returned 404.
- **Empty defect log**: no defects have been submitted or confirmed; the deployment access observation is a blocker, not a confirmed application defect.