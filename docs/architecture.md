# Architecture

Konman captures project context during AI-assisted development, keeps it as project-owned records, and makes selected context available to people and tools. The main path is:

```mermaid
flowchart LR
    A[Tool hook or saved transcript] --> B[Redacted raw event]
    B --> C[Extraction request]
    C --> D[Proposed context records]
    D --> E[Human review]
    E --> F[Project context files]
    F --> G[CLI, AGENTS.md, GUI, MCP, generated docs]
```

A transcript can also be backfilled from a saved vendor file. The parser normalizes it into the same event shape before it is saved in the raw queue.

## Main responsibilities

- The installed `konman` command enters through the `konman.cli:main` entry point in `pyproject.toml`. `cli.py` defines command options and coordinates many user workflows.
- `ContextEngine` knows the project root and `.context/` location. It initializes folders, checks records and links, follows stale requirements into decisions, mines Git history, requests model extraction, and updates the managed `AGENTS.md` section.
- `models.py` defines the shape and allowed values for each record. `context_graph.py` brings those types together for graph display and safe GUI edits.
- `storage.py` centralizes safe file writes. `redaction.py` filters likely secrets before capture or provider requests.
- `config.py` writes supported tool adapters and manages provider settings and credentials. `transcripts/` discovers and normalizes saved transcript formats.
- `documentation.py` renders project context as Markdown or optional PDF. `gui_app.py` presents an optional local editor and graph view.

## Two kinds of state

The project data in `.context/` is intended to be reviewable and shareable, except for `.raw/`, which is temporary and sensitive. Global provider settings and credentials live under the user's home configuration and operating-system credential store, not in the project context files.

The context graph is the shared record format; commands, GUI, MCP, generated summaries, and documents are different ways to create, inspect, validate, or present it. A generated summary is not the source of truth when the underlying YAML is available.

## Trust and limits

Konman records context; it does not control what an AI tool can edit. Tool instructions and local Git hooks are advisory, not access controls. Redaction is best-effort. Model extraction produces candidates for review, not verified facts. Tool hooks and transcript parsers must be checked against the exact application versions in use.

For details on a specific path, see the [code map](contributing/code-map-and-boundaries.md) and feature workflows.
