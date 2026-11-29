# Architecture

RepoInspector separates scanning, reporting, API and presentation concerns. The following diagram is a conceptual view derived from the documented capabilities, not a claim about exact module names or internal call order.

```mermaid
flowchart LR
    L[Local source] --> S[Inspection engine]
    G[Public GitHub snapshot] --> S
    S --> A[Inventory and Python AST]
    S --> H[Static heuristics]
    S --> D[Documentation and test evidence]
    O[Optional OSV data] --> R[Analysis results]
    A --> R
    H --> R
    D --> R
    R --> Q[Versioned scoring and coverage]
    Q --> P[(SQLite history)]
    Q --> I[CLI and FastAPI]
    P --> I
    I --> W[Web dashboard and report exports]
```

## Component responsibilities

| Area | Technologies and responsibilities |
| --- | --- |
| Scanning | Python, AST traversal, bounded processing and static indicators |
| External integrations | HTTPX, GitHub snapshots and optional OSV lookups |
| Persistence | SQLAlchemy and SQLite |
| Service interface | FastAPI, validation and structured errors |
| Presentation | CLI, browser-native JavaScript, responsive CSS and semantic HTML |
| Reporting | JSON, CSV, Markdown, HTML and PDF serialization |
| Packaging | Python package, Docker/Compose and GitHub Actions configuration |

## Boundaries

The inspected code is data, not an executable workload. External integrations introduce network boundaries, while the history and exports introduce local data-handling considerations.

For implementation-level details such as package paths, API contracts, database schema and configuration defaults, consult the reviewed source. They are not specified by the publication guide.

See [Testing and Verification](Testing-and-Verification).
