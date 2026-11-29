# Limitations and Troubleshooting

## Known scope

- Structural analysis is Python-only.
- Supported dependency formats and advisory severity coverage are limited.
- Test evidence is static; target tests are not executed or measured.
- Private GitHub repositories are not supported.
- Security findings are heuristic and require review.
- Release verification still needs to be checked against the actual verification record.

## Diagnostic guidance

The following are suggested checks, not documented error codes or confirmed implementation behaviors.

| Symptom | What to inspect |
| --- | --- |
| Public repository cannot be inspected | Confirm repository visibility, network access, service availability, rate limits and the application's reported error |
| Local files are missing from analysis | Check the selected root, exclusions, resource limits and analysis coverage |
| Non-Python structural metrics are absent | Python is the supported structural-analysis language |
| Dependency advisories are missing | Check whether OSV lookups were enabled, dependency versions are supported and the lookup succeeded |
| Scores differ between runs | Compare target revision, configuration, coverage and scoring version |
| CLI or dashboard does not start | Check the package's installation instructions, runtime and configuration |
| Docker or Compose fails | Inspect the supplied Docker configuration and startup logs; complete smoke tests |
| A report contains sensitive information | Keep it private, inspect the redaction behavior and sanitize before sharing |

When filing a bug, include the project version, environment, sanitized configuration, expected behavior and actual error. Never attach credentials or confidential repository data.

See [Security and Dependencies](Security-and-Dependencies) and [Testing and Verification](Testing-and-Verification).
