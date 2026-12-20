# Integrations

Konman connects to development tools by writing their configuration files and, where supported, parsing saved transcripts. These are separate capabilities: a tool may support setup hooks but not transcript backfill, or vice versa.

## Setup adapters

`konman setup TOOL` dispatches to an adapter in `config.py`. Since 1.1.6, setup also installs the shared Konman agent skill at `.agents/skills/konman/SKILL.md`; an existing skill at that path is preserved. The adapter creates or merges tool-specific instruction and hook files, then setup refreshes `AGENTS.md`. Setup is intended to preserve unrelated settings and be safe to repeat, but inspect the generated files and test them with the exact installed tool version.

Supported setup names are `antigravity`, `claude-code`, `codex`, `vsc-copilot`, `cursor`, and `kiro`. Their hook formats and supported events differ. The README describes known limitations for each integration. A successful setup only means configuration was written; it does not prove that the host application invoked it.

## Transcript sources

`transcripts/__init__.py` contains source discovery and normalization for `claude-code`, `codex`, `cursor`, `copilot`, `kiro`, and `antigravity`. The common `TranscriptEvent` has a source, session ID, role, timestamp, text, and stable event ID. The CLI's backfill path applies cursor and redaction behavior before writing raw events.

## Provider configuration

`config.py` maps known provider names to one of the supported request formats: `openai-compatible`, `anthropic`, `gemini`, or `ollama`. `konman config` stores non-secret provider settings in the user's configuration directory and puts API keys in the operating-system credential store when available. The engine builds the provider request and reads the response for extraction.

Provider formats describe wire protocols, not every provider's custom behavior. A custom endpoint must implement one of the supported formats. Ollama can run without a hosted API key.

## Diagnostics and verification

Use `konman doctor` to inspect project and adapter state. `konman doctor --source NAME` checks transcript discovery; `--check-api` performs an optional network reachability probe. For a new adapter, test both fresh setup and merging into an existing user configuration. For a new transcript layout, use sanitized fixture data and verify malformed records do not prevent later valid records from being processed.

Hooks, parser layouts, and provider endpoints can change between vendor releases. File an issue with the tool name, version, operating system, and sanitized diagnostics. Do not attach raw prompts, credentials, or private transcripts.
