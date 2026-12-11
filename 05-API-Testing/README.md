# API Testing

This folder contains the StaffHub API test materials:

- [API_Test_Cases.md](./API_Test_Cases.md) and [API_Test_Cases.csv](./API_Test_Cases.csv) — API case definitions and recorded outcomes.
- [StaffHub_API.postman_collection.json](./StaffHub_API.postman_collection.json) — collection for local/dev use; the collection itself was not executed in the recorded run.
- [evidence/API_Supplemental_Results_2026-12-02.json](./evidence/API_Supplemental_Results_2026-12-02.json) — existing request/response evidence.

Recorded API checks used a direct-HTTP runner against an isolated local API. Use state-changing requests only against an approved, disposable local/dev environment; never point them at production.
