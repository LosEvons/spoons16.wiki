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

Quick audit checklist (security researcher)

1. Dependency review
   - pip-audit or pipdeptree inside a venv
2. Static analysis
   - bandit / flake8 / mypy where relevant
3. Backend review
   - Inspect caspoon/backends for r2 integrations and external calls
4. Input handling
   - Review file parsing and any subprocess invocation paths
5. CI & secrets
   - Review .github/workflows for tokens, secrets, or over-privileged runners
6. Runtime safety
   - Run analysis in isolated VM/container; limit resources and timeouts

Quick commands

```
# dependency audit
pip install pip-audit && pip-audit

# static scan
pip install bandit && bandit -r caspoon

# container scan (if using images)
trivy image <image>
```

Where to start: open `caspoon/main.py` and `caspoon/core` to understand orchestration, then inspect `caspoon/recon` and `caspoon/backends` for data flow and external interactions.
