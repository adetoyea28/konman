# Development Guide

Konman supports Python 3.10 and later. The CI matrix tests Python 3.10, 3.11, and 3.12 on Windows, macOS, and Linux. The core package uses Click, Pydantic, ruamel.yaml, and keyring. GUI and PDF dependencies are optional extras.

## Install for development

From the repository root:

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

To work on optional features, install their extras:

```bash
python -m pip install -e ".[gui,pdf]"
```

## Run checks

The regression suite uses the standard library `unittest` runner:

```bash
python -m unittest discover -s tests -v
```

Build a package distribution with:

```bash
python -m pip install build
python -m build
```

Tests should cover observable behavior, not just helper output. For CLI changes, use Click's `CliRunner` where appropriate. For integrations, test both new configuration and safe merging with existing user data. For capture and extraction, test privacy filters, malformed input, retries, and proposal status as relevant.

## Before opening a change

- Run the focused regression test while iterating, then the full suite for changes that cross modules.
- Update this guide or the relevant feature page when behavior, command options, or extension steps change.
- Never use real credentials or raw personal/project transcripts in fixtures. Use sanitized examples.
- Keep user data and existing configuration intact in tests; use temporary directories.

CI also builds a wheel and runs `konman --help` after installation. See [code map and contribution boundaries](code-map-and-boundaries.md) before changing saved formats, capture privacy, or generated user files.
