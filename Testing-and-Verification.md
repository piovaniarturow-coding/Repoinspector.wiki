# Testing and Verification

Version 0.1.0 is a release candidate. The authoritative record of actual results is [`docs/verification.md`](https://github.com/piovaniarturow-coding/RepoInspector/blob/HEAD/docs/verification.md) in the source repository.

The publication guide describes Pytest fixtures, mock transports, API integration tests, CLI subprocess tests and Chromium UI tests. It does not provide pass counts, coverage percentages or successful CI runs.

## Pre-release verification checklist

- [ ] Review the verification record and source code.
- [ ] Run tests on Python 3.12 and 3.13.
- [ ] Run Ruff and mypy.
- [ ] Run direct browser E2E tests.
- [ ] Run a dependency audit and review the findings.
- [ ] Verify real public GitHub and OSV calls and rate-limit handling.
- [ ] Build the Docker image and verify Compose startup.
- [ ] Check that screenshots and documentation match the reviewed release.
- [ ] Review GitHub Actions results and resolve failures.

These are checks to perform or confirm in the verification record, not assertions that they have all passed.

## Reproducible review

Use sanitized fixtures, record the source revision and environment, retain relevant logs, and distinguish mocked integrations from real service calls. Follow the test commands in the reviewed source configuration.

Do not label unexecuted or skipped checks as passed. Tag the release only after reviewing the actual results.

See [Contributing and Releases](Contributing-and-Releases).
