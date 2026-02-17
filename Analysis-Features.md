# Analysis & Features — concise index and audit checklist 🔎

Architecture (where to look)

```mermaid
graph LR
  CLI[CLI / __main__] --> Runner[ReconRunner]
  Runner --> Report[ExecutableReport]
  Report --> FileInfo[FileInfo]
  Report --> Protections[Protections]
  Report --> Strings[Strings]
  Report --> Imports[Imports]
  Runner --> Backends[Backends / r2]
  Backends --> Radare2[radare2]
```

Key features and source locations

- Multi-backend analysis — caspoon/backends
- Core orchestration (ReconRunner) — caspoon/core
- Recon modules (file, strings, protections) — caspoon/recon
- CLI / entrypoint — caspoon/__main__.py, caspoon/main.py
- TUI — caspoon/ui (see TUI guide in docs)
- Tests & quality — caspoon/tests, pyproject.toml, requirements-dev
- Documentation — caspoon/docs (TUI guide, OVERVIEW, testing docs)

Where to start: open `caspoon/main.py` and `caspoon/core` to understand orchestration, then inspect `caspoon/recon` and `caspoon/backends` for data flow and external interactions.
