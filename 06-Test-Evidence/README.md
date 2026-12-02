# Test Evidence Guide

This folder contains genuine UI screenshots captured from the local StaffHub build on 2026-12-02. They are exploratory interface evidence only; they do not represent formal test-case passes. No employee data is visible in these captures. Formal execution outcomes are recorded separately in [Execution_Run_2026-12-02.md](../04-Test-Execution/Execution_Run_2026-12-02.md); no screenshots were captured specifically for that run.

## Captured screenshots

| File | What it shows |
|---|---|
| `evidence/StaffHub_Employees_Empty_2026-12-02.png` | Empty employee directory, search/filter controls, and Add employee actions. |
| `evidence/StaffHub_Dashboard_Empty_2026-12-02.png` | Dashboard zero totals and empty/recent-employee states. |
| `evidence/StaffHub_Create_Employee_Form_2026-12-02.png` | Blank create form and default Active status. |
| `evidence/StaffHub_Create_Required_Validation_2026-12-02.png` | Eight required-field messages after a blank create-form submission; no record was submitted. |

## Capture genuine evidence

For each executed case, capture only what is needed to show the actual result:

1. Use a confirmed non-production environment and synthetic test data.
2. Capture the full relevant UI area, including page context and validation/confirmation message.
3. For API tests, save the Postman request method/URL, sanitized request body, HTTP status, and response body. Exclude tokens, cookies, secrets, and real employee data.
4. Record date/time, tester, environment/build, viewport, Test Case ID, and the action immediately preceding the result.
5. Preserve failed behavior before retrying or cleaning up.
6. Link the evidence filename in the workbook and any defect report.
7. Remove or permanently redact personal or sensitive information before committing evidence.

## Naming convention

For formal cases: `<TC-ID>_<short-description>_<YYYY-MM-DD>_<sequence>.png`.

For exploratory snapshots: `StaffHub_<screen>_<state>_<YYYY-MM-DD>.png`.

## Storage

Place approved captures under `06-Test-Evidence/evidence/`. Keep exploratory screenshots clearly distinguished from formal test-case evidence. Link evidence to a case only after executing that case's complete steps.
