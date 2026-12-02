# Test Evidence Guide

This evidence area starts empty. No screenshots, request/response captures, or test results have been fabricated.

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

`<TC-ID>_<short-description>_<YYYY-MM-DD>_<sequence>.png`

For example, use the naming pattern only when a real capture exists; this guide contains no example screenshot.

## Storage

Place approved captures under `06-Test-Evidence/evidence/`. The directory contains only a `.gitkeep` placeholder until real, sanitized evidence is captured.
