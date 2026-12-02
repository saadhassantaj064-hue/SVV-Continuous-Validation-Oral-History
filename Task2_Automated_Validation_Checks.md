# Task 2: Automated Validation Checks

Each check runs automatically in the CI pipeline on every push and pull request, and traces back to a criterion in Task 1.

> **Note:** The "Actual result" and "Pass/Fail" columns show an **illustrative sample pipeline run**. In a real run, these values are produced by the test runner and written to the validation report. The sample includes one failing check to show how a failure is recorded.

| Check ID | Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|----------|-------------------|----------------------------|-----------------|---------------|-----------|
| AC-01 | Functional correctness (QC-01) | Unit tests `test_publish_requires_consent` (6 cases): publish with consent, without consent, with expired or missing permission record. | Publish succeeds only when consent is granted. All other cases are rejected and the status stays `DRAFT`. | 6 of 6 tests passed. Unconsented publish was rejected in every case. | **Pass** |
| AC-02 | Functional correctness (QC-02) | Integration tests `test_public_search_excludes_private` (8 cases): seed the database with public and private interviews and run keyword, date, and name searches as an anonymous user. | 0 private interviews returned. | 8 of 8 tests passed. 0 private records in results. | **Pass** |
| AC-03 | Functional correctness (QC-03) | Parameterized tests `test_incomplete_record_rejected` (10 cases): omit each required field in turn, plus empty strings and null values. | Each incomplete record is rejected with HTTP 400 and a field-specific error. No row is saved. | 10 of 10 tests passed. No incomplete record saved. | **Pass** |
| AC-04 | Reliability (QC-04) | Full regression suite (120 unit and integration tests) run on every commit. | 100% pass, 0 unhandled exceptions. | 120 of 120 tests passed. 0 unhandled exceptions. | **Pass** |
| AC-05 | Performance (QC-05) | Load test (e.g. k6 or Locust) with 10,000 seeded interviews and 50 concurrent users, 3 search scenarios. | p95 response time is 2.0 s or less. Error rate is below 1%. | p95 = 1.4 s. Error rate = 0%. 3 of 3 scenarios passed. | **Pass** |
| AC-06 | Security (QC-06) | Access-control tests `test_private_access_denied` (7 cases): anonymous and non-admin users request private records, recordings, and admin endpoints. | HTTP 401 or 403 for every request. No private data in the response. | 7 of 7 tests passed. All unauthorized requests were denied. | **Pass** |
| AC-07 | Security (QC-06) | Injection tests `test_input_sanitization` (4 cases): SQL injection and XSS payloads sent to the search and upload forms. Dependency vulnerability scan (e.g. `pip-audit` or `npm audit`) also runs. | Payloads are neutralized. No high or critical vulnerabilities in dependencies. | 4 of 4 tests passed. | **Pass** |
| AC-08 | Maintainability (QC-07) | Linter (e.g. `flake8` or `eslint`) and complexity analysis (e.g. `radon`). | 0 lint errors. Complexity is 10 or less per function. | 0 lint errors. Maximum complexity = 8. | **Pass** |
| AC-09 | Maintainability (QC-07) | Coverage measurement (e.g. `pytest --cov`) with a threshold of 80%. | Line coverage is at least 80%. | Coverage = 76%. Below the 80% threshold (the `consent_service` module has untested branches). | **Fail** |
| AC-10 | Usability (QC-08) | Accessibility scan (e.g. `axe-core` or `pa11y`) on the upload form and search page. Form tests also check that error messages name the field. | 0 critical or serious WCAG 2.1 AA violations. Messages name the field. | 5 of 5 checks passed. 0 critical or serious violations. | **Pass** |

## Summary of this sample run

- Checks executed: 10
- Checks passed: 9
- Checks failed: 1 (AC-09, coverage below threshold)
- Pipeline outcome: **Failed.** A failing quality gate blocks the merge until the coverage gap is fixed.
