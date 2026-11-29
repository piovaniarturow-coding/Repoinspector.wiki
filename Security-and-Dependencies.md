# Security and Dependencies

## Static security indicators

RepoInspector identifies potential security issues through static source rules and provides review guidance. Credentials detected by those rules are redacted. Redaction is not a guarantee that every sensitive value will be detected or removed.

Review each finding in context. Heuristics can miss issues or flag benign patterns, and the tool does not replace a security audit.

## Optional OSV integration

The project can query OSV for supported exact package versions. Dependency format coverage and advisory severity information are limited in this release.

An omitted or unsupported dependency should not be treated as vulnerability-free. Similarly, a failed lookup must not be interpreted as a successful clean result. Examine the available coverage and lookup evidence.

GitHub retrieval and OSV lookups involve external services. Review the implementation and network configuration before enabling them in sensitive environments; the publication guide does not specify the exact request fields.

## Safe operation

Use controlled inputs, configure processing limits, and review exported reports before sharing them. Avoid committing tokens, local databases, private reports or credentials.

For vulnerabilities in RepoInspector itself, prefer private GitHub vulnerability reporting once the repository owner enables it.

See [Limitations and Troubleshooting](Limitations-and-Troubleshooting).
