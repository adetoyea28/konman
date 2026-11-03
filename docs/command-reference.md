# Command Reference

The `konman` executable is registered by `pyproject.toml` and commands are defined in `src/konman/cli.py`. Run `konman COMMAND --help` for current options and defaults.

## Workspace and records

| Command | Purpose |
| --- | --- |
| `init` | Create the `.context/` layout and manifest. |
| `record` | Prompt for and save a manual context record. |
| `review` | List, inspect, edit, approve, or reject proposals. |
| `resolve` | Answer or defer questions, handle risks, or reconcile stale decisions. |
| `state` | Print a terminal summary of active context and pending raw captures. |
| `sync` | Mark decisions that depend on stale requirements for review and refresh `AGENTS.md`. |
| `check` | Read-only graph, schema, reference, and staleness audit; `--strict` also fails on proposals. |
| `doctor` | Diagnose project data, configured adapters, transcript discovery, and optionally API reachability. |

See [Context lifecycle](workflows/context-lifecycle.md).

## Capture and extraction

| Command | Purpose |
| --- | --- |
| `hook` | Accept a tool event on standard input and save a redacted raw capture when the project can be located. |
| `backfill` | Discover or read transcript files and incrementally save normalized events. |
| `tail` | Deprecated Copilot backfill alias. Prefer `backfill --source copilot`. |
| `mine` | Find explicit reasoning clues in recent Git commit messages and propose Change and Source records. |
| `extract` | Send redacted capture chunks to a configured provider and save evidence-backed proposed records. |
| `clean` | Preview or delete raw captures older than a specified age. |

See [Capture and extraction](workflows/capture-and-extraction.md).

## Tools and handoff

| Command | Purpose |
| --- | --- |
| `setup TOOL` | Write or merge adapter files for a supported development tool. |
| `handoff FROM TO` | Write a context pack and configure the destination adapter. |
| `mcp` | Run the read-only MCP server over standard input and output. |

See [Integrations](workflows/integrations.md) and [GUI, MCP, and generated files](workflows/gui-mcp-and-generated-outputs.md).

## Configuration and output

| Command | Purpose |
| --- | --- |
| `config` | Inspect, save, migrate, or clear provider settings and credentials. |
| `doc` | Generate a Markdown or optional PDF context document. |
| `gui` | Start the optional local graph editor. |
| `setup-hooks` | Add the managed `konman check` block to the active pre-commit hook. |
| `disable-hooks` | Remove only Konman's managed pre-commit block. |

See [Integrations](workflows/integrations.md) for provider configuration and [GUI, MCP, and generated files](workflows/gui-mcp-and-generated-outputs.md) for output details.
