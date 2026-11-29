# History and Reports

RepoInspector stores analysis history locally using SQLite and supports comparison of saved analyses through its CLI and dashboard.

## Comparison

For a useful comparison, use consistent target revisions or clearly identify the changes between revisions. Check the configuration, score version, coverage and optional advisory lookup status before interpreting score changes.

The analysis history is local. Do not commit the database or generated reports containing private data.

## Export formats

The following formats are listed as supported. Suggested uses are guidance, not a specification of exact export fields.

| Format | Suggested use |
| --- | --- |
| JSON | Structured downstream processing |
| CSV | Tabular review |
| Markdown | Repository documentation and review notes |
| HTML | Browser-based presentation |
| PDF | Portable review document |

Use the implemented CLI or dashboard export controls. The publication guide does not specify export schemas, database paths, retention behavior or filename options.

Before sharing a report, inspect its contents for private paths, source excerpts, repository metadata and other sensitive information. Do not rely solely on credential redaction.

See [Quality Metrics and Scoring](Quality-Metrics-and-Scoring) and [Security and Dependencies](Security-and-Dependencies).
