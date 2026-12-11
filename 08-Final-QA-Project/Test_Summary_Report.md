# StaffHub Manual QA — Test Summary

**Report date:** 2026-12-02
**Formal execution status:** All planned cases executed locally; one UI case failed
**Test cases planned:** 50 UI/functional cases and 20 API cases
**Passed / Failed / Blocked / Not Applicable:** 69 / 1 / 0 / 0
**Not Run:** 0

## Summary

On 2026-12-02, all 50 UI cases and all 20 API cases were executed against the local StaffHub build. Forty-nine UI cases passed, one responsive mobile case failed, and all 20 API cases passed. UI execution used the VS Code integrated Chromium browser; API checks used a temporary Python standard-library HTTP runner, not Postman. Outcomes are recorded in the [initial run report](../07-Test-Results/Execution_Run_2026-12-02.md), [continuation report](../07-Test-Results/Execution_Run_2026-12-02_Continuation.md), [execution workbook](../07-Test-Results/Test_Execution_Workbook.xlsx), and [API_Test_Cases.csv](../05-API-Testing/API_Test_Cases.csv). No cases remain Not Run.

The local build uses source commit `6c807fa`, Django REST Framework, and SQLite. The supplied URL `https://staffhub-nine.vercel.app/` returned Vercel `404: NOT_FOUND`; read-only GET requests to its employee-list and dashboard API paths also returned HTTP 404. No deployed test was run and its revision is unconfirmed. The deployment 404 is an access limitation, not an asserted application defect. All test records were synthetic and removed; the local database returned to zero employees. Seven supplemental screenshots from the initial run, 22 screenshots from the continuation run, and two TC-050 dashboard follow-up screenshots are catalogued in the [evidence guide](../07-Test-Results/Evidence_Guide.md); API responses are stored separately.

## Execution totals

| Test set | Planned | Passed | Failed | Not Run |
|---|---:|---:|---:|---:|
| UI / functional | 50 | 49 | 1 | 0 |
| API | 20 | 20 | 0 | 0 |
| **Total** | **70** | **69** | **1** | **0** |

The workbook summary covers the 50 UI cases. API case results are tracked separately in the API CSV; the Postman collection itself was not executed.

## Defects

One issue was confirmed during TC-049: the mobile layout clips essential dashboard, directory, create-form, and profile content. It is recorded as DEF-001 (High severity, P1 priority, New) in the defect log. This finding does not mean the application has no other defects.

## Remaining coverage and limitations

1. Retest TC-049 and DEF-001 after the mobile layout is corrected.
2. Verify the currently deployed application after its 404 is resolved; its revision remains unconfirmed.
3. Repeat browser certification in standalone Microsoft Edge or Google Chrome if required; this run used VS Code integrated Chromium.
4. The Postman collection has not been run; API cases were exercised via direct local HTTP requests.
5. Seven initial screenshots are supplemental captures; 22 screenshots document the continuation run and two more document TC-050 dashboard follow-up checks. API response evidence is a separate JSON file.

## Conclusion

All planned cases were executed locally, but TC-049 failed and the deployed revision remains unavailable. No overall release recommendation is made. Fix and retest DEF-001, then verify the deployed application when accessible.
