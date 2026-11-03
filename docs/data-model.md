# Data Model

Konman stores project context as linked YAML records under `.context/`. Keeping these records in the project lets developers and supported tools share context across sessions and providers.

## Record types

| Concept shown to people | Stored type and ID | Location | Purpose |
| --- | --- | --- | --- |
| Requirement | `requirement`, `R-001` | `requirements/R-001.yaml` | A project constraint or preference. |
| Decision | `decision`, `D-001` | `decisions/D-001.yaml` | A chosen option, its reason, and any considered alternatives. |
| Protected boundary | `boundary`, `B-001` | `boundaries.yaml` | A path with a rule describing how it may be changed. All boundaries share one YAML file. |
| Source | `evidence`, `E-001` | `evidence/E-001.yaml` | A source location or excerpt that supports a context claim. |
| Change | `change`, `C-001` | `changes/C-001.yaml` | An implementation change, with optional links to decisions, requirements, files, and verification. |
| Question | `question`, `Q-001` | `questions/Q-001.yaml` | An open information gap that can be answered or deferred. |
| Risk | `risk`, `X-001` | `risks/X-001.yaml` | A possible adverse outcome with likelihood, impact, and resolution. |
| Component | `object`, `O-001` | `objects/O-001.yaml` | A named component, technology, service, or other entity and its properties. |

“Source” and “Evidence” refer to the same node type. “Component” and “Object” refer to the same node type. The CLI and saved-data paths keep the older `evidence` and `object` names for compatibility; the GUI and generated documentation use Sources and Components.

## Project files

- `.context/manifest.yaml` holds project-level settings, including the redaction patterns read by capture and extraction.
- `.context/.raw/` holds temporary captured or backfilled events before extraction. It contains sensitive text and is meant to be ignored by Git.
- `.context/state/` holds current state, handoff history, and transcript cursors or processing state.
- `AGENTS.md` may contain user-written text and a Konman-managed summary section. Konman updates only the marked section when the markers are present.

`konman init` creates the standard folders and manifest. Some features create their folder when needed, but callers should not assume every optional folder exists before initialization.

## Links and validation

Records use typed IDs to link to other records. For example, a decision evaluation points to a requirement ID, and an evidence record can point to the records it supports. `models.py` defines record fields and allowed status values; graph code checks whether referenced IDs exist and whether that link is allowed.

Boundary links point outward to requirements, risks, and questions. Ordinary nodes cannot use a boundary as a general related node. Evidence can relate to non-evidence nodes. These rules are also used when the GUI offers link choices.

`konman check` reads saved files and reports malformed records, missing links, stale decisions, and raw-folder ignore problems. `konman check --strict` also reports proposals awaiting review. It does not repair the data. The GUI has its own save-time checks so edits can be rejected before they are written.

## Lifecycle

Most extracted records begin as `proposed`. Reviewing a proposal either rejects it with a reason or activates it. Questions and risks use their own lifecycle values; stale decisions use `needs_review` until reconciled. The precise values differ by type, so consult the model in [`models.py`](../src/konman/models.py) before changing lifecycle behavior.

IDs, folder names, and field meanings are part of the saved-data format. Changes to them need tests for existing data and a clear compatibility or migration story.
