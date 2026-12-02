# Test Environment and Access Record

## Environment inventory

| Environment | Address / source | Observation on 2026-12-02 | Test suitability |
|---|---|---|---|
| Public source | `https://github.com/AbramOnthatile/StaffHub` | Initially only README was available; backend/frontend were pushed as commit `6c807fa` during this task. Source exposes React/Vite and Django REST Framework/SQLite. | Source available; deployed revision not confirmed. |
| User-supplied deployment | `https://staffhub-nine.vercel.app/` | Returned Vercel `404: NOT_FOUND` during checks before and after the source push. No dashboard or employee workflow could be inspected. | Blocked for deployed functional testing. |
| Local source workspace | Separate local `StaffHub` working tree | Contains the same committed backend/frontend source at `6c807fa`. | Suitable for test setup after selecting an isolated database and confirming the build. |
| Local API target | `http://127.0.0.1:8000/api` | Route/base URL appears in the inspected local frontend/backend source. A Postman collection is provided for local/dev use. Collection was not executed in this QA task. | Do not point mutating calls at production. |

## Inspected technology (source commit 6c807fa)

- React, Vite, JavaScript, Bootstrap 5, React Router, Axios, React Icons.
- Python, Django, Django REST Framework, `django-filter`, `drf-spectacular`.
- SQLite database at `backend/db.sqlite3`, managed by Django migrations.
- No authentication is implemented in the inspected local source.

This is not a verified description of the currently deployed application.

## Execution environment record

| Attribute | Value |
|---|---|
| Inspection date | 2026-12-02 |
| Workstation OS | Windows |
| Browser | VS Code browser automation; exact browser engine/version not exposed to this record |
| Viewport | Not recorded for the deployed app because the route returned 404 |
| Backend/API build | Source commit `6c807fa`; deployment association unverified |
| Database | Local source specifies SQLite; no deployed database was inspected |
| Tester | Not entered |

## Environment setup before test execution

1. Obtain a reachable build and confirm its source revision.
2. Use a disposable QA SQLite database or a dedicated staging database.
3. Confirm CORS/API URL and verify the UI reaches that backend.
4. Record browser name/version, viewport, app build/commit, API URL, and database reset state in the workbook.
5. Create synthetic test records only after confirming the environment is non-production.
