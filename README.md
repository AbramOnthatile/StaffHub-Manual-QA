# StaffHub Manual QA Portfolio

This repository contains planning, manual test scenarios and cases, recorded test execution, defect tracking, API test assets, and supporting evidence for the StaffHub employee-management application. It is organized as a software testing and quality assurance portfolio; it does not contain or modify the StaffHub application source.

## Recorded test status

The existing execution records are dated **2026-12-02** and cover the local StaffHub build at source commit `6c807fa`. They report 50 UI/functional cases and 20 API cases executed: 49 UI cases passed, one UI case failed (TC-049), and all 20 API cases passed. No cases remained Not Run. The API checks used a temporary direct-HTTP runner; the Postman collection was not run. These are historical recorded outcomes, not a claim that tests were rerun as part of this repository reorganization.

The supplied deployment returned HTTP 404 during the recorded inspection, and its revision was unverified. No deployed tests were performed and no release recommendation was made. DEF-001 records the confirmed local mobile-layout clipping issue. See the [final QA report](./08-Final-QA-Project/Test_Summary_Report.md) and [execution records](./07-Test-Results/).

## Repository structure

```text
StaffHub-Manual-QA/
├── 01-Test-Plans/
├── 02-Manual-Testing/
├── 03-Test-Cases/
├── 04-Bug-Reports/
├── 05-API-Testing/
├── 06-Automation-Testing/
├── 07-Test-Results/
├── 08-Final-QA-Project/
└── README.md
```

| Folder | Purpose and key contents |
|---|---|
| [01-Test-Plans](./01-Test-Plans/) | Test plan, strategy, scope/requirements traceability, and environment record |
| [02-Manual-Testing](./02-Manual-Testing/) | Scenario inventory and traceability to test cases |
| [03-Test-Cases](./03-Test-Cases/) | Detailed UI/functional cases in CSV and JSON formats |
| [04-Bug-Reports](./04-Bug-Reports/) | Defect log and report template |
| [05-API-Testing](./05-API-Testing/) | API cases, Postman collection, and captured API response evidence |
| [06-Automation-Testing](./06-Automation-Testing/) | Reserved for automation assets; no automation scripts or results were present in the existing materials |
| [07-Test-Results](./07-Test-Results/) | Execution reports, workbook, preliminary feedback record, evidence guide, and screenshots |
| [08-Final-QA-Project](./08-Final-QA-Project/) | Final QA summary report and portfolio-level conclusion |

Each folder README describes its purpose and the expected contents. The evidence guide distinguishes exploratory screenshots, supplemental captures, and continuation-run evidence. API response evidence is stored separately from UI screenshots.

## Safe use

The API collection includes state-changing requests and is intended for an isolated local/dev environment only. Do not run mutation requests against production. Existing records use synthetic test data; preserve the distinction between expected results, recorded observations, and unverified deployment behavior.
