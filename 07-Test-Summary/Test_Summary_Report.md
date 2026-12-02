# StaffHub Manual QA — Test Summary

**Report date:** 2026-12-02
**Execution status:** Not started
**Test cases planned:** 50 UI/functional cases; API cases are separately listed
**Passed / Failed / Blocked / Not Applicable:** 0 / 0 / 0 / 0
**Not Run:** 50

## Summary

The test plan, scenarios, source-informed cases, execution workbook, defect template, evidence instructions, and local/dev Postman collection have been prepared. No functional test case has been executed for this QA project.

The first inspection of `AbramOnthatile/StaffHub` found only `README.md`; backend and frontend source were subsequently pushed at commit `6c807fa`. The supplied URL `https://staffhub-nine.vercel.app/` returned Vercel `404: NOT_FOUND` after the push, so no deployed functional case was run and the deployed revision is not confirmed. The 404 is recorded as an access blocker, not asserted as a confirmed application defect.

## Execution totals

| Status | Count |
|---|---:|
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Applicable | 0 |
| Not Run | 50 |

Counts are initial values and will update in `04-Test-Execution/Test_Execution_Workbook.xlsx` as cases are executed.

## Defects

The defect log is empty. This means no defects have been reported/confirmed in this QA run; it does not mean the application is defect-free.

## Readiness blockers

1. Provide a reachable deployment or a confirmed local build of the intended SUT.
2. Confirm whether the deployment corresponds to source commit `6c807fa`.
3. Confirm the post-create behavior: the supplied feature brief says refresh the directory; the inspected client navigates to the created profile.
4. Confirm a disposable database for CRUD/API tests.

## Conclusion

No quality or release recommendation can be made from unexecuted cases. Once the SUT is accessible and its version confirmed, record outcomes in the workbook and regenerate this summary from execution data.
