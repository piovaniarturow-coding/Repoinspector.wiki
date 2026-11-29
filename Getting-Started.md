# Getting Started

## Requirements and preparation

Use the reviewed source distribution of RepoInspector. Python 3.12 and 3.13 are the versions named in the release verification checklist; check the package metadata for the declared runtime requirements.

The project includes a Python package, a CLI, a FastAPI-backed dashboard and Docker/Compose configuration. Use the original installation instructions and inspect the supplied configuration before starting either interface.

An isolated environment and a disposable test repository are recommended for the first inspection. GitHub and OSV access require network connectivity when used; local inspection does not inherently require a GitHub download.

## First inspection

1. Select a local directory containing non-sensitive sample code, or a public GitHub repository.
2. Set exclusions and resource limits that fit the target.
3. Decide whether optional OSV queries are appropriate.
4. Submit the target through the CLI or dashboard.
5. Review the inventory, static findings, documentation/test evidence, scores and coverage.
6. Save or compare the analysis and export a suitable report.

RepoInspector does not execute the target code. Test evidence is not an executed test suite, and the absence of security findings is not a clean bill of health.

## Next steps

- [Repository Inputs and Analysis](Repository-Inputs-and-Analysis)
- [CLI and Web Dashboard](CLI-and-Web-Dashboard)
- [Quality Metrics and Scoring](Quality-Metrics-and-Scoring)
