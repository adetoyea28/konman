---
name: konman
description: Use Konman to read or maintain durable project context, including requirements, decisions, boundaries, risks, and open questions. Activate when the repository has a .context directory or Konman-generated AGENTS.md, or when asked to capture, review, or validate project context.
---

# Konman project context

Use Konman when durable project context is relevant; it is not required for every coding task.

## When to use it

- At the start of work in a repository with `.context/` or a Konman-generated `AGENTS.md`, read `AGENTS.md` and the relevant records under `.context/` before making related changes.
- When a user gives a durable requirement, decision, constraint, risk, or unresolved question, help preserve it in Konman's project context rather than relying on chat history alone.
- When reviewing existing context, checking consistency, or handing work to another configured assistant.
- For capture or setup tasks involving Konman adapters, hooks, transcript backfill, or MCP.

## How to use it

- If Konman is not initialized, `konman init --dir <project>` creates the `.context/` store. To configure an assistant, run `konman setup <tool> --dir <project>`; supported tools are listed by `konman setup --help`.
- Read `AGENTS.md` as an index, then inspect the relevant `.context/` records. Use `konman state --dir <project>` for a concise status view, or the configured read-only MCP tools to query context.
- Use `konman record --help` to record known context. Do not invent facts or silently turn suggestions into approved requirements or decisions.
- Captured conversations can be processed with `konman extract --dir <project>`. Extraction may send redacted transcript text to the configured provider and creates proposals, not approved facts. Check provider data-use policies first; have a person review proposals with `konman review` before relying on them.
- Use `konman check --dir <project>` to audit saved context. Use `konman sync --dir <project>` after relevant context changes to refresh generated `AGENTS.md` and propagate staleness.
- Run `konman <command> --help` to confirm options for the installed version. Inspect generated files and preserve unrelated user configuration.

Konman context and generated instructions are advisory, not a security boundary. Do not use capture, extraction, or cleanup commands in ways that expose private data or remove user data without authorization.
