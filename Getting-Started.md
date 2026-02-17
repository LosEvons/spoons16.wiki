# Quick Start — Evaluator-focused 🧭

Goal: get a working analysis environment and run a quick artefact check.

```mermaid
flowchart TB
  Clone[Clone repository] --> Install[Install dependencies]
  Install --> Build[Install package]
  Build --> Run[Run CLI or TUI]
  Run --> Test[Run quick tests / captures]
```

Steps:

1. Clone

```
# clone repository and enter the caspoon package
git clone https://github.com/LosEvons/spoons16.git
cd spoons16/caspoon
```

2. Install (recommended: virtual environment)

```
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -e ".[dev]"
```

3. Quick run

```
# CLI (JSON output)
caspoon /bin/ls > report.json

# TUI
caspoon --ui /path/to/binary
```

4. Basic tests

```
pytest -m "not slow"
```

Notes: perform analysis in an isolated VM/container and capture logs and outputs for triage.
