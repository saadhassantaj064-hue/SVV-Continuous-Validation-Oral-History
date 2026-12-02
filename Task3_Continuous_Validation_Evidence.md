# Task 3: Continuous Validation Evidence

The following evidence is generated and preserved automatically on **every** CI pipeline execution. It is stored as build artifacts (for example, GitHub Actions artifacts retained for at least 90 days), so each result can be traced to the code that produced it.

## Required evidence

| Evidence required | Information to be recorded | Source / format |
|-------------------|----------------------------|-----------------|
| Validation test results | Total tests run, number passed, number failed, number skipped, and execution time. | JUnit XML (`test-results.xml`) |
| Quality check outcomes | For each criterion (QC-01 to QC-08): satisfied or not satisfied, with the measured value against its threshold (for example, coverage 76% vs 80%, p95 1.4 s vs 2.0 s). | `quality-outcomes.json` |
| Failed validation conditions | For each failed check: check ID, test or tool name, expected vs actual result, error message or stack trace, affected file or module, and the related quality criterion. | `failures.log` and the failed entries in the report |
| Software version | Git commit identifier (full SHA), branch name, author, commit timestamp, and pull request number if applicable. | `${GITHUB_SHA}`, `git log -1` |
| Pipeline execution status | Successful or failed, with run ID, start and end time, trigger (push or pull request), and which stage failed. | CI run metadata |
| Validation report | Overall validation summary: commit ID, date, totals, list of criteria satisfied and not satisfied, failed conditions, pipeline status, and a merge-allowed or merge-blocked decision. | `validation-report.md` (or HTML) |

## Supporting evidence (recommended)

| Evidence | Information to be recorded |
|----------|----------------------------|
| Coverage report | Line coverage percentage per module (`coverage.xml`). |
| Performance results | p50 and p95 response times, throughput, and error rate from the load test. |
| Security scan results | Dependency vulnerabilities by severity, and injection test outcomes. |
| Accessibility report | Violations by severity and the affected pages. |

## Sample validation report (from the sample run in Task 2)

| Field | Value |
|-------|-------|
| Git commit identifier | `a1b2c3d4e5f6...` (full 40-character SHA recorded in the real run) |
| Branch | `feature/consent-check` |
| Total tests | 165 |
| Tests passed | 164 |
| Tests failed | 1 |
| Quality criteria satisfied | 9 of 10 checks (QC-01 to QC-06, QC-08, and the lint part of QC-07) |
| Quality criteria not satisfied | QC-07 (coverage 76%, threshold 80%) |
| Failed validation condition | AC-09: line coverage below 80% (`consent_service` module has untested branches) |
| Pipeline execution status | **Failed** (quality gate: coverage) |
| Overall result | Merge blocked until coverage is restored to 80% or more |

## Retention and traceability rules

1. Evidence files are uploaded even when the pipeline fails (`if: always()`).
2. Every evidence file includes the commit SHA, so any result can be traced back to the exact code version.
3. Evidence is retained for the defined period and is read-only once published.
4. The pipeline fails if any evidence file is missing.
