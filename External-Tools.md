# External Tools — recommended for end users 🧰

Essential (for richer analysis):

- radare2 — deep disassembly and interactive analysis (install via package manager)
- checksec — quick checks for PIE/NX/RELRO/canary
- file, strings, binutils — basic binary metadata and string extraction
- Docker / VM — isolate analysis of untrusted binaries

Developer / audit tools (optional):

- pip-audit — dependency vulnerability checks
- bandit — Python static security scanner
- trivy — container image scanner (if using Docker)

Examples

```
# install r2 and checksec on Debian/Ubuntu
sudo apt install -y radare2 checksec file binutils

# basic container isolation example
docker run --rm -it -v "$(pwd)":/data python:3.10 bash
pip install -e ".[dev]"
caspoon /data/binary
```

Disclosure: file security issues via GitHub Issues (label `security`) or follow repository SECURITY.md if present.
