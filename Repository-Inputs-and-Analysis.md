# Repository Inputs and Analysis

## Supported sources

| Source | Scope |
| --- | --- |
| Local directory | Inspect files on the local filesystem |
| Public GitHub repository | Retrieve and inspect a public repository snapshot |
| Private GitHub repository | Not supported in version 0.1.0 |

The project provides configurable exclusions and resource limits, as well as secure archive processing for repository inspection. Consult the implementation for exact supported input formats, thresholds and archive validation rules.

## Static analysis workflow

- Inventory source files within the configured scope.
- Analyze Python structure using AST-based metrics.
- Identify unused imports, maintenance markers and potential security findings.
- Assess documentation and test evidence.
- Optionally perform OSV lookups for supported exact dependency versions.
- Produce versioned scores with explicit coverage.

Structural analysis is Python-only. An inventory of other file types should not be interpreted as equivalent structural-analysis coverage.

## Comparing sources responsibly

For repeatable reviews, keep the target revision, exclusion choices, resource limits and optional dependency lookup settings consistent. Record these choices separately if the report does not include them. Public snapshots can change over time.

No target source code is executed as part of the inspection.

Continue to [Quality Metrics and Scoring](Quality-Metrics-and-Scoring) or [Security and Dependencies](Security-and-Dependencies).
