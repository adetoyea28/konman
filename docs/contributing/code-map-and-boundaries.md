# Code Map and Contribution Boundaries

Konman turns project context into records that can be stored in Git, reviewed by people, and read by development tools. Most changes should follow the existing path from a command or integration, through the owning module, to validated files under `.context/`.

## Package map

| Area | Main file | What it owns |
| --- | --- | --- |
| CLI and workflows | [`cli.py`](../../src/konman/cli.py) | Click commands and much of the coordination between features. Start here to trace a command, then keep core logic in its owning module where practical. |
| Project context | [`engine.py`](../../src/konman/engine.py) | Project paths, initial folders, graph checks, stale-decision checks, Git mining, model requests, and the managed part of `AGENTS.md`. |
| Record shapes | [`models.py`](../../src/konman/models.py) | Pydantic schemas, valid status values, and allowed relationship types. |
| Graph editing | [`context_graph.py`](../../src/konman/context_graph.py) | Shared node definitions, graph links, record loading, ID allocation, reference checks, and safe GUI saves. |
| Tool and provider setup | [`config.py`](../../src/konman/config.py) | Tool adapter files, provider settings, and API credential storage. |
| Transcript input | [`transcripts/__init__.py`](../../src/konman/transcripts/__init__.py) | Source discovery and conversion of known transcript layouts into common events. |
| Secret filtering | [`redaction.py`](../../src/konman/redaction.py) | Pattern-based redaction for text and structured values. It cannot guarantee that every sensitive value is found. |
| File writes | [`storage.py`](../../src/konman/storage.py) | Atomic writes, new-file creation, and `.context/.raw/` ignore handling. |
| Context documents | [`documentation.py`](../../src/konman/documentation.py) | Markdown rendering and optional PDF output from saved project context. |
| Optional graph UI | [`gui_app.py`](../../src/konman/gui_app.py) | Streamlit screens; it delegates record loading and saving to `ContextWorkspace`. |
| Regression tests | [`tests/test_command_fixes.py`](../../tests/test_command_fixes.py) | CLI and cross-feature regression coverage. Add focused tests here unless a dedicated test module becomes necessary. |

## Changes that need extra care

These areas are open to contribution, but their behavior is part of the user-facing contract:

- **Saved records:** Node names, ID prefixes, fields, status values, folder names, and relationship rules affect existing `.context/` data. Consider migration and backward compatibility before changing them.
- **Privacy:** Capture, backfill, redaction, extraction, and credentials handle potentially sensitive content. Never describe redaction as complete protection; avoid adding raw content to logs or tests.
- **Evidence and review:** Extracted claims must remain proposed and tied to exact human-authored quotes. A quote shows where a claim came from; it does not prove the claim is true.
- **User configuration:** Tool adapters and Git hooks must preserve unrelated settings and commands, and setup should remain safe to repeat.
- **Validation:** `ContextEngine.check_graph_validity` and `ContextWorkspace` both check graph relationships for their own use. Keep these rules aligned when changing node types or references.
- **Generated files:** `AGENTS.md` includes a Konman-managed section between markers while allowing user-owned content around it. Do not replace the entire file without preserving that content.
- **Vendor behavior:** Hook formats and transcript locations vary by application version. A generated adapter does not prove that the application ran it.

Do not bypass `ContextWorkspace.save` for GUI edits: it validates records and links, checks that the file has not changed since loading, and writes safely. Do not bypass the established atomic-write helpers for shared context data.

## A useful change checklist

1. Find the owning module and trace the existing behavior from its command or caller.
2. Keep saved data and user configuration compatible, or document a deliberate migration.
3. Add a regression test for the changed behavior and relevant failure cases.
4. Update the matching feature guide and command reference when behavior changes.
5. Run the focused test, then the full test suite for changes that cross feature boundaries.
