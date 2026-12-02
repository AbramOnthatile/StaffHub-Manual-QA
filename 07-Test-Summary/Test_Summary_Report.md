# StaffHub Manual QA — Test Summary

**Report date:** 2026-12-02
**Formal execution status:** Partial local execution completed
**Test cases planned:** 50 UI/functional cases and 20 API cases
**Passed / Failed / Blocked / Not Applicable:** 48 / 0 / 0 / 0
**Not Run:** 22 UI cases

## Summary

On 2026-12-02, 28 selected UI test cases and all 20 API cases passed against the local StaffHub build. UI execution used the VS Code integrated Chromium browser; API execution used a temporary Python standard-library HTTP runner, not Postman. Detailed outcomes are recorded in [Execution_Run_2026-12-02.md](../04-Test-Execution/Execution_Run_2026-12-02.md), the [execution workbook](../04-Test-Execution/Test_Execution_Workbook.xlsx), and [API_Test_Cases.csv](../08-API-Testing/API_Test_Cases.csv). The 22 other UI cases remain Not Run.

The local build uses source commit `6c807fa`, Django REST Framework, and SQLite. The supplied URL `https://staffhub-nine.vercel.app/` returned Vercel `404: NOT_FOUND`; read-only GET requests to its employee-list and dashboard API paths also returned HTTP 404. No deployed test was run and its revision is unconfirmed. The deployment 404 is an access limitation, not an asserted application defect. All test records were synthetic and removed; the local database returned to zero employees. Existing screenshots are exploratory, not evidence for the formal run.

## Execution totals

| Test set | Planned | Passed | Failed | Not Run |
|---|---:|---:|---:|---:|
| UI / functional | 50 | 28 | 0 | 22 |
| API | 20 | 20 | 0 | 0 |
| **Total** | **70** | **48** | **0** | **22** |

The workbook summary covers the 50 UI cases. API case results are tracked separately in the API CSV; the Postman collection itself was not executed.

## Defects

The defect log is empty. No defect was confirmed in the executed cases. This does not mean the application is defect-free.

## Remaining coverage and limitations

1. The 22 unexecuted UI cases cover remaining validation boundaries, error states, and responsive behavior.
2. Verify the currently deployed application after its 404 is resolved; its revision remains unconfirmed.
3. Repeat browser certification in standalone Microsoft Edge or Google Chrome if required; this run used VS Code integrated Chromium.
4. The Postman collection has not been run; API cases were exercised via direct local HTTP requests.
5. No screenshots were captured specifically for this execution run; the existing four screenshots remain exploratory evidence only.

## Conclusion

The executed local cases passed, but the suite is incomplete and the deployed revision was unavailable. No overall release recommendation is made. Continue with the remaining UI cases in the isolated local environment and record only observed results.
