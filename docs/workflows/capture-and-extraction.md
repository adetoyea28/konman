# Capture and Extraction

Konman separates collecting source material from turning it into project context. This gives people a chance to inspect proposed records before they become active.

## Capture from a live tool event

A configured tool hook runs `konman hook --event ...`. The generic hook command reads a bounded JSON payload from standard input, finds the project `.context/.raw/` directory, removes selected local path metadata, applies built-in and project-specific redaction patterns, and creates a new raw event file. It is designed to fail open so capture problems do not block the host tool. A failed or unsupported hook therefore does not mean the session was captured.

## Backfill saved transcripts

`konman backfill --source NAME` discovers known transcript files, or accepts explicit `--source-path` files. The source parser converts recognized vendor records into common user/assistant events. Backfill uses cursors and event IDs to resume after appends and avoid saving the same event again. `--dry-run` parses and reports without writing events or cursors. Formats and locations vary by tool version; inspect the counts and resulting captures.

`konman mine` is a separate input path: it scans recent Git commit messages for explicit reasoning clues and writes proposed Change and Source records. It does not inspect source-code diffs to infer intent.

## Extract reviewable context

`konman extract` reads supported files from `.context/.raw/`, splits long captures into chunks, redacts the text sent to the configured provider, and requests selected record types. The model response is checked before records are written. A candidate is kept only when it has a short exact quote found in human-authored text from that same chunk. Unsupported candidates are omitted. Each saved candidate is `proposed`; quote provenance does not establish that the claim is true.

The processing state records completed node types and failed attempts so an interrupted extraction can be retried. Re-running extraction can request another node type from an existing capture. Provider requests may contain redacted transcript text, so users must review provider data policies and the capture itself.

## Human review

Use `konman review` to inspect proposals and approve, edit, or reject them. Active records then become available to normal context readers. Use `konman clean --older-than DAYS` to preview old raw files; deletion requires an explicit non-dry-run invocation.

## Data handling limits

Raw captures may include prompts, assistant output, or other private project material. They are ignored by Git, but that does not remove them from the local machine. Redaction uses patterns and can miss secrets or personal information. Review and manage captures as sensitive data; do not treat `.raw/` as a secure vault.
