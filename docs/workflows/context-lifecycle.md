# Context Lifecycle

This workflow covers context entered by a person or proposed from another source, then kept useful as the project changes.

## Start a project context store

`konman init` calls `ContextEngine.init_folders()`. It creates `.context/`, the record folders, `.raw/`, state folders, and a manifest if one is not already present. It also adds a managed ignore entry for `.context/.raw/` without replacing the rest of `.gitignore`.

## Add a record

`konman record --type TYPE --id PREFIX-NNN` asks for the fields for that type, validates the record against its model, writes it under `.context/`, and refreshes the managed part of `AGENTS.md`. Boundary records go in `boundaries.yaml`; other node types use one YAML file per record.

The command validates the record shape, but it does not replace a full graph check. Run `konman check` to find missing or invalid links across the saved graph.

## Review proposals

`konman review` lists records with `proposed` status. `konman review --id ID` lets a person inspect, edit, approve, or reject one. Approval records who reviewed it and when, then activates it. Rejecting requires a reason. Questions and risks move to their open state when approved. A proposed record stays out of normal active context until reviewed.

## Resolve open work

- `konman resolve Q-001 --answer TEXT` answers a question; `--defer REASON` keeps it open for later.
- `konman resolve X-001 --mitigate TEXT`, `--accept-risk RATIONALE`, or `--close-risk REASON` records how a risk is handled.
- When a requirement is superseded or disproven, decisions that evaluated it may need review. `konman sync` marks affected decisions `needs_review` and refreshes `AGENTS.md`. `konman resolve D-001` replaces stale requirement links and asks for an updated reason before reactivating the decision.

## Check and share context

`konman check` is a read-only audit of saved data. It checks schemas, references, stale-decision state, the manifest, and whether `.raw/` is ignored. Add `--strict` to fail when proposals are still waiting for review. It reports problems; it does not fix them.

`AGENTS.md` is a short generated summary for assistant instruction channels, not a replacement for the complete records. `konman doc` creates a fuller Markdown or optional PDF document. See [GUI, MCP, and generated files](gui-mcp-and-generated-outputs.md) for other read paths.
