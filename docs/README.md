# Developer Guide

Konman keeps project context in a repository so AI assistants and developers can refer to the same requirements, decisions, protected paths, and supporting evidence. This guide explains how the code provides that behavior and where changes belong.

## Read in this order

1. [Code map and contribution boundaries](contributing/code-map-and-boundaries.md) to find the owner of a feature and learn which changes need extra care.
2. [Architecture](architecture.md) for the main data path and module responsibilities.
3. [Data model](data-model.md) for node types, IDs, files, links, and lifecycle states.
4. [Context lifecycle](workflows/context-lifecycle.md) for recording, reviewing, resolving, and validating context.
5. [Capture and extraction](workflows/capture-and-extraction.md) for the path from a tool session to reviewable records.
6. [Integrations](workflows/integrations.md) for tool setup and transcript support.
7. [Command reference](command-reference.md) for the complete CLI map.
8. [GUI, MCP, and generated files](workflows/gui-mcp-and-generated-outputs.md) for other ways context is read or presented.
9. [Development guide](contributing/development.md) and [extension guides](contributing/extension-guides.md) to make and test changes.

## Where to start

- To understand one command, start at its Click command in `src/konman/cli.py`, then follow calls into the owning module.
- To change stored records, read the data model first. Existing `.context/` files are user data and must remain readable.
- To add a capture source, follow the transcript extension guide and test with sanitized examples.
- To change how an assistant receives context, inspect the adapter or MCP path and preserve existing user configuration.

The [README](../readme.md) remains the installation and user guide. It also documents operational limits, including best-effort redaction and vendor-specific hook behavior.
