# Installation — Prerequisites & optional tools ⚙️

Requirements

- Python 3.10+
- pip, virtualenv
- Git

Quick install examples

Debian / Ubuntu

```
sudo apt update
sudo apt install -y git python3.10 python3.10-venv python3-pip build-essential
```

macOS (Homebrew)

```
brew update
brew install git python3
```

Windows (Chocolatey)

```
choco install -y git python
```

Project install

```
cd spoons16/caspoon
python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

pip install -e ".[dev]"
```

Optional external tools (enable deeper analysis)

- radare2 (r2) — advanced disassembly and analysis
- checksec — quick ELF/PE protection checks
- file, strings, binutils — basic binary inspection
- r2pipe — Python bindings for radare2 (installed via pip)

Tip: install optional tools in your analysis VM/container if you need richer results; Caspoon degrades gracefully when external tools are not present.
