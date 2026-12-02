# Test Environment and Access Record

## Environment inventory

| Environment | Address / source | Observation on 2026-12-02 | Test suitability |
|---|---|---|---|
| Public source | `https://github.com/AbramOnthatile/StaffHub` | Public GitHub tree contained only `README.md` (`# StaffHub`). No application source or API spec was available there. | Insufficient to identify a deployed build. |
| User-supplied deployment | `https://staffhub-nine.vercel.app/` | Browser showed Vercel `404: NOT_FOUND`. No dashboard or employee workflow could be inspected. | Blocked for functional testing. |
| Local source workspace | Separate local `StaffHub` working tree | Contains untracked React/Vite frontend and Django REST Framework backend with SQLite. The owner has not confirmed that these files match the public deployment. | Suitable only after owner confirms source and starts an isolated test environment. |
| Local API target | `http://127.0.0.1:8000/api` | Route/base URL appears in the inspected local frontend/backend source. A Postman collection is provided for local/dev use. Collection was not executed in this QA task. | Do not point mutating calls at production. |

## Inspected technology (local files only)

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
| Backend/API build | Not available from public repository/deployed route |
| Database | Local source specifies SQLite; no deployed database was inspected |
| Tester | Not entered |

## Environment setup before test execution

1. Obtain a reachable build and confirm its source revision.
2. Use a disposable QA SQLite database or a dedicated staging database.
3. Confirm CORS/API URL and verify the UI reaches that backend.
4. Record browser name/version, viewport, app build/commit, API URL, and database reset state in the workbook.
5. Create synthetic test records only after confirming the environment is non-production.
