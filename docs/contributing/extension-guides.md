# Extension Guides

Follow an existing feature from its command to storage and tests before adding a new one. Keep the saved context format consistent across the CLI, graph editor, validation, and generated views.

## Add a context node type

A node type touches several shared paths. Coordinate changes to:

1. `models.py` for the record schema and allowed values.
2. `context_graph.py` for type names, ID prefix, folder, label, template, and relationship validation used by the GUI.
3. `engine.py` for graph loading, reference checks, and any generated summary or MCP-facing behavior that should include the new type.
4. `cli.py` for manual recording, review, extraction, and resolution behavior that applies to this type.
5. `documentation.py` and `gui_app.py` for generated documents and graph editing.
6. Tests for valid and invalid records, ID allocation, links, lifecycle changes, extraction, and rendering as applicable.

Not every type needs every lifecycle action. Add only behavior that fits its purpose. Preserve existing IDs, folders, and status values unless a migration is part of the change.

## Add a transcript source

1. Add the source name to `SOURCES` and implement discovery and normalization in `transcripts/__init__.py`.
2. Normalize recognized records into `TranscriptEvent`; keep user and assistant roles distinct and ignore unsupported or empty events.
3. Add sanitized fixtures or focused test values for the vendor layout, including malformed records and duplicate events.
4. Check the CLI backfill behavior for cursor resume, deduplication, redaction, dry-run, and file rotation.
5. Update the integration guide and README's vendor limitations with the tested application version and operating system.

Hook setup and transcript parsing are separate. A new transcript parser does not automatically add a live hook adapter.

## Add a tool adapter

Add the adapter writer in `config.py` and wire it to the `setup` group in `cli.py`. Preserve unrelated configuration, validate existing file shapes, and make repeated setup safe. Test both a fresh project and a project with existing user settings. Document required host versions and events; do not claim capture works until tested in the host application.

## Add a provider format

Update provider format validation and defaults in `config.py`, request construction and response parsing in `ContextEngine.execute_llm_distillation`, plus the CLI configuration behavior. Test successful parsing, malformed responses, missing required settings, and credential handling without network calls or real keys. Keep provider-specific behavior behind the supported format boundary and document limitations.
