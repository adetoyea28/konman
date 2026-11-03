# GUI, MCP, and Generated Files

Several features present context to people or tools without changing the role of `.context/` as the stored project data.

## Local GUI

Install the `gui` extra and run `konman gui`. The command starts Streamlit bound to `127.0.0.1` and passes it the selected project directory. The GUI loads records into a graph, lets users inspect and edit YAML-backed records, and offers lifecycle actions for proposals, questions, risks, and stale decisions.

`ContextWorkspace` in `context_graph.py` owns GUI loading and saving. Before an edit is written, it validates the model and links and checks that the source file has not changed since it was loaded. Keep GUI writes on this path. The GUI is optional and its dependencies are not needed for the core CLI.

## MCP server

`konman mcp` serves read-only tools over standard input and output. It exposes project context, protected boundaries, decision search, and typed node listing. It reads the saved context; it does not provide tools to edit records. Because the protocol uses standard output for messages, additional informational output must not corrupt that stream.

## Generated assistant summary

`ContextEngine.compile_agents_md()` updates a marked Konman section in the project's `AGENTS.md`. It summarizes active requirements, decisions, boundaries, and selected current records. Content outside the markers is retained. The summary is intentionally shorter than the underlying record set.

## Context documents and handoff packs

`konman doc` uses `documentation.py` to render project overview, record types, boundaries, and current state as Markdown. PDF output uses the optional `pdf` extra. The generated document excludes raw captures and internal extraction state.

`konman handoff FROM TO` writes a context pack containing project context and a Git status summary, then configures the destination tool adapter. It does not disable the previous tool. Treat the handoff pack as project data and inspect it before sharing.
