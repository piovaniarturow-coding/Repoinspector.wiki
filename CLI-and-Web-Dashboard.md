# CLI and Web Dashboard

RepoInspector exposes the same analysis engine through a command-line interface and a responsive web dashboard.

| Interface | Typical use |
| --- | --- |
| CLI | Scripted reviews and terminal-oriented inspection |
| Web dashboard | Interactive exploration and comparison of saved results |

## CLI workflow

Use the installed command's help and the original package documentation to identify the supported command name, arguments, input options and export syntax. Supply a local directory or public GitHub snapshot, configure the inspection, and review its results.

The publication guide does not provide the executable name or CLI flags, so no unverified command examples are included here.

## Dashboard workflow

Start the application using the source distribution's launch instructions. The web interface uses browser-native JavaScript, responsive CSS and semantic HTML, with light and dark themes.

Use the dashboard to review analysis findings, scores, coverage, saved analyses and report exports. The precise screen layout and control labels should be checked against the reviewed release.

## API

The backend uses FastAPI and structured validation. Consult the actual route definitions or API documentation exposed by the configured application for endpoint paths, request schemas and response formats.

See [Architecture](Architecture) for the component overview and [History and Reports](History-and-Reports) for export guidance.
