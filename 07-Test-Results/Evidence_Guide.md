# Test Evidence Guide

This guide indexes evidence captured from the local StaffHub build on 2026-12-02: four exploratory screenshots, seven supplemental screenshots captured after the initial run, 22 screenshots captured during the continuation run, and two additional TC-050 dashboard screenshots captured during follow-up verification. The employee data shown is synthetic. Initial-run supplemental captures illustrate selected states but are not contemporaneous proof of every original test step. Continuation and follow-up captures are linked to executed cases, including the failed mobile-layout case. API request and response evidence is stored separately in [API_Supplemental_Results_2026-12-02.json](../05-API-Testing/evidence/API_Supplemental_Results_2026-12-02.json). See the [initial run report](./Execution_Run_2026-12-02.md) and [continuation report](./Execution_Run_2026-12-02_Continuation.md).

## Continuation-run screenshots

| Case | File | What it shows |
|---|---|---|
| TC-006 | `evidence/TC-006_Dashboard-API-Failure_2026-12-02_1.png` | Dashboard API connection-error state. |
| TC-006 | `evidence/TC-006_Dashboard-Loading_2026-12-02_1.png` | Dashboard loading indicator while response was delayed. |
| TC-022 / TC-028 | `evidence/TC-022_Employee-Inactive-Today-Hire-Date_2026-12-02_1.png` | Saved synthetic employee with Inactive status and today’s hire date. |
| TC-024 | `evidence/TC-024_Invalid-Email_2026-12-02_1.png` | Email-format validation message. |
| TC-025 / TC-031 | `evidence/TC-025_Duplicate-Employee-Number_2026-12-02_1.png` | Backend duplicate-number field message and form-level alert. |
| TC-026 | `evidence/TC-026_Duplicate-Email_2026-12-02_1.png` | Backend duplicate-email field message. |
| TC-027 | `evidence/TC-027_Future-Hire-Date_2026-12-02_1.png` | Future hire-date validation on create. |
| TC-032 | `evidence/TC-032_Create-API-Failure_2026-12-02_1.png` | Create request connection-error state. |
| TC-035 | `evidence/TC-035_Missing-Employee_2026-12-02_1.png` | Missing employee route and 404 message. |
| TC-036 | `evidence/TC-036_Return-To-Directory_2026-12-02_1.png` | Directory after returning from the profile. |
| TC-039 | `evidence/TC-039_Duplicate-Email-On-Edit_2026-12-02_1.png` | Duplicate email validation on edit. |
| TC-039 | `evidence/TC-039_Duplicate-Number-On-Edit_2026-12-02_1.png` | Duplicate employee-number validation on edit. |
| TC-040 | `evidence/TC-040_Future-Hire-Date-Edit_2026-12-02_1.png` | Future hire-date validation on edit. |
| TC-045 | `evidence/TC-045_Profile-Delete-Directory_2026-12-02_1.png` | Directory after confirming profile deletion. |
| TC-047 | `evidence/TC-047_Directory-Loading-State_2026-12-02_1.png` | Directory loading indicator while response was delayed. |
| TC-048 | `evidence/TC-048_Directory-API-Failure_2026-12-02_1.png` | Directory API connection-error state, not an empty state. |
| TC-049 | `evidence/TC-049_Mobile-Dashboard_2026-12-02_1.png` | Dashboard clipped at 390 × 844. |
| TC-049 | `evidence/TC-049_Mobile-Directory_2026-12-02_1.png` | Directory content clipped at 390 × 844. |
| TC-049 | `evidence/TC-049_Mobile-Create-Form_2026-12-02_1.png` | Create form fields clipped at 390 × 844. |
| TC-049 | `evidence/TC-049_Mobile-Profile_2026-12-02_1.png` | Profile details clipped at 390 × 844. |
| TC-050 | `evidence/TC-050_Tablet-Directory_2026-12-02_1.png` | Employee table in contained horizontal scroll at 768 × 1024. |
| TC-050 | `evidence/TC-050_Desktop-Directory_2026-12-02_1.png` | Directory at 1366 × 768. |
| TC-050 | `evidence/TC-050_Tablet-Dashboard_2026-12-02_1.png` | Dashboard at 768 × 1024; synthetic employee and dashboard metrics visible. |
| TC-050 | `evidence/TC-050_Desktop-Dashboard_2026-12-02_1.png` | Dashboard at 1366 × 768; synthetic employee and dashboard metrics visible. |

## Supplemental screenshots from the initial run

These were captured after the initial run and illustrate states associated with previously passed cases.

| File | What it shows |
|---|---|
| `evidence/TC-001_Dashboard-Empty_2026-12-02_1.png` | Dashboard zero totals and empty state for TC-001. |
| `evidence/TC-020_Create-Employee-Success_2026-12-02_1.png` | Fictional employee profile and create-success notification for TC-020. |
| `evidence/TC-021_Persist-After-Reload_2026-12-02_1.png` | Fictional employee profile after reload for TC-021. |
| `evidence/TC-023_Required-Field-Validation_2026-12-02_1.png` | Eight required-field messages after a blank create-form submission for TC-023. |
| `evidence/TC-034_Edit-Form-Prefilled_2026-12-02_1.png` | Prefilled edit form for the fictional employee for TC-034. |
| `evidence/TC-044_Delete-Confirmed_2026-12-02_1.png` | Empty directory and delete-success notification for TC-044. |
| `evidence/TC-046_Empty-Directory_2026-12-02_1.png` | Empty directory and Add employee action for TC-046. |

## Exploratory screenshots

These are exploratory observations and are not linked to formal test-case passes.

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

Place approved UI captures under `07-Test-Results/evidence/`. Keep exploratory screenshots clearly distinguished from formal test-case evidence. API request/response evidence belongs in `05-API-Testing/evidence/`. Link evidence to a case only after executing that case's complete steps.
