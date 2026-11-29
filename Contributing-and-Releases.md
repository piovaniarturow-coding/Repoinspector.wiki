# Contributing and Releases

Review the repository's contribution, security and license policies before opening a change.

## Contributions

- Reproduce the issue using a sanitized or synthetic fixture.
- Explain the affected analysis rule, integration or user workflow.
- Include regression tests where practical.
- Document changes to coverage, scoring semantics or user-facing behavior.
- Run the applicable checks and report both successful and outstanding results.

Use private vulnerability reporting for sensitive issues once enabled. Do not publish raw secrets or reports containing private data.

## Release 0.1.0

The candidate includes local and public GitHub repository inspection, Python AST analysis, static findings, optional OSV integration, explainable scores, SQLite history, CLI and dashboard access, and five report export formats.

Complete the [verification checklist](Testing-and-Verification) before tagging the actual reviewed commit. The repository is intended to be public and MIT-licensed; confirm the rights-holder notice before publication.

After verification, the publication guide specifies an annotated tag:

```bash
git tag -a v0.1.0 -m "RepoInspector v0.1.0"
git push origin v0.1.0
```

Run these commands only from the reviewed source repository, not from the Wiki checkout. If the code changed during review, regenerate any release archive from the tagged source.

Do not publish fabricated CI status or claim checks that were not performed.
