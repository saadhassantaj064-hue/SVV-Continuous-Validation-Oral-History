# Task 1: Software Quality Validation Criteria

**System:** Digital Oral History Archive
**Role:** Software Quality Validation Engineer

Each criterion is measurable, meaning it can be checked automatically with a clear pass/fail threshold.

| ID | Quality attribute | Validation criterion | Expected result |
|----|-------------------|----------------------|-----------------|
| QC-01 | Functional correctness | An interview can be published only if its `consent_granted` flag is `true` and a signed permission record is attached. The publish function is called with and without permission. | Publishing with permission succeeds (status `PUBLISHED`). Publishing without permission is rejected with an error and the status stays `DRAFT`. 100% of consent test cases behave correctly. |
| QC-02 | Functional correctness | Interviews marked `PRIVATE` or `UNPUBLISHED` are excluded from public search results. Run the public search against a dataset containing both public and private interviews. | 0 private interviews appear in any public search result. Only `PUBLISHED` interviews are returned. |
| QC-03 | Functional correctness (data validation) | Interview records are checked for required fields: title, interviewee name, interview date, recording file, consent status. Submit records with each field missing in turn. | Every incomplete record is rejected with a field-specific validation error (HTTP 400). Nothing is saved to the database. Complete records are accepted. |
| QC-04 | Reliability | The full regression suite (unit and integration tests) is run on every commit to detect unexpected failures introduced by code changes. | 100% of regression tests pass. 0 unhandled exceptions or crashes during the test run. Any failure blocks the merge. |
| QC-05 | Performance | Search is run against a dataset of 10,000 interviews, with 50 concurrent requests. | The 95th-percentile response time is 2 seconds or less. The error rate is below 1%. |
| QC-06 | Security | Unauthenticated and non-admin users try to reach private interview records, recordings, and admin endpoints (publish, edit, delete). | The server returns HTTP 401 or 403 for every unauthorized attempt. No private data is exposed. Inputs are protected against SQL injection and XSS test payloads. |
| QC-07 | Maintainability | Static analysis and test coverage are measured on the source code: linting, cyclomatic complexity, and line coverage. | 0 lint errors. Complexity is 10 or less per function. Line coverage is at least 80%. |
| QC-08 | Usability (where applicable) | The upload/metadata form and the public search page are checked with an automated accessibility scan and form-message tests. | 0 critical or serious accessibility violations (WCAG 2.1 AA). Validation errors name the field that needs correction. |

## Mapping to the identified problems

| Organizational problem | Covered by |
|------------------------|------------|
| Interviews published without permission | QC-01 |
| Private interviews in public search | QC-02, QC-06 |
| Incomplete interview information accepted | QC-03, QC-08 |
| Searching is too slow | QC-05 |
| Code changes cause unexpected failures | QC-04, QC-07 |
