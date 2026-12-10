# StaffHub Manual Test Strategy

## Approach

Use risk-based manual testing, organized by dashboard, directory, create, profile, edit, delete, validation, and responsive behavior. Begin with environment and read-only smoke checks. Proceed to mutations only in an isolated QA database populated with synthetic records. Use boundary and negative data to verify backend validation instead of trusting browser-only checks.

## Test levels and techniques

| Level | Technique | Focus |
|---|---|---|
| UI functional | Scenario-based manual execution | Routes, displayed data, actions, feedback, and error states |
| UI validation | Positive, negative, and boundary-value checks | Required values, malformed email, duplicate identifiers, future dates, allowed status |
| API functional | Postman requests against local/dev only | CRUD status codes, JSON fields, filters, pagination, invalid data, missing resources |
| Responsive | Browser viewport checks | Navigation, forms, tables, dialogs, overflow at desktop/tablet/mobile sizes |
| Regression | Re-run affected cases after a fix | Preserve existing create/read/update/delete and filtering behavior |

## Prioritization

- **P1 / High**: create/update/delete, unique constraints, missing-resource handling, data integrity, and dashboard totals.
- **P2 / Medium**: search, department/status filters, pagination, field display, and common validation paths.
- **P3 / Low**: visual refinements and less common layout details.

All priorities are planning priorities, not statements about observed defects.

## Execution and evidence

1. Confirm environment URL, application build/revision, browser, viewport, and database isolation.
2. Record preconditions and unique test data before execution.
3. Execute steps in order; record actual behavior separately from the expected result.
4. Set one status (`Passed`, `Failed`, `Blocked`, `Not Applicable`, or `Not Run`) and include evidence references.
5. For a failure, repeat once in a clean state, then create a defect with reproducible data and steps.
6. Clean up synthetic data and verify cleanup.

Do not execute the Postman collection against production; its create/update/delete requests are state-changing.

## Coverage and traceability

`02-Test-Scenarios/Test_Scenarios.csv` maps scenario IDs to `03-Test-Cases/test-cases.csv`. The workbook is the execution source of record. API cases have separate `API-###` IDs and are documented under `08-API-Testing`.

## Status definitions

- `Not Run`: no execution has occurred.
- `Passed`: actual result matches the expected result for the recorded environment.
- `Failed`: reproducible mismatch; open a defect.
- `Blocked`: execution could not continue due to an external prerequisite.
- `Not Applicable`: approved exclusion with rationale.

Never use `Passed` to mean “looks correct from source” or “the page loaded once.”
