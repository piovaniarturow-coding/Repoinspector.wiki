# Quality Metrics and Scoring

RepoInspector combines static indicators into deterministic, versioned scores with explicit analysis coverage. The scores are review aids rather than certificates of correctness.

| Indicator | Interpretation |
| --- | --- |
| Source inventory | Context for the inspected source |
| Python AST complexity | Structural complexity indicators for Python |
| Unused imports | Potential cleanup opportunities |
| Maintenance markers | Possible unfinished work or review targets |
| Documentation evidence | Evidence relevant to documentation |
| Test evidence | Static evidence of testing, not executed tests |
| Security findings | Heuristic issues and optional advisory results |

## Reading a score

Review the underlying evidence and its coverage before interpreting an aggregate. A score based on incomplete coverage does not demonstrate that excluded or unsupported files were evaluated.

When comparing analyses, consider whether the repository revision, configuration, score version and availability of external advisory data are comparable.

Exact score dimensions, weights, formulas, normalization and thresholds are not specified in the publication guide. Use the scoring implementation and its technical documentation for numeric interpretation; do not infer a grading scale from this page.

See [History and Reports](History-and-Reports) for comparison guidance.
