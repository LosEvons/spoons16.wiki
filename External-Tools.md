# External Tools

Caspoon integrates with external tools to provide enhanced analysis. This page explains what each tool provides and how to install them.

## Overview

Caspoon works with just Python dependencies, but external tools unlock additional features:

| Tool | Status | Provides |
|------|--------|----------|
| Python deps | **Required** | Core functionality |
| `file` | Recommended | File type detection, architecture |
| `strings` | Recommended | String extraction (has fallback) |
| `checksec` | Optional | Security feature detection |
| `radare2` | Optional | Advanced disassembly, functions |

Check what's available on your system:
```bash
caspoon --capabilities
```

## Core Python Dependencies

### textual
**Purpose:** Terminal UI framework  
**Status:** Required  
**Version:** ≥0.40.0

Modern TUI framework powering the interactive interface.

**Installation:**
```bash
pip install textual
```

### pyelftools
**Purpose:** ELF file parsing  
**Status:** Required  
**Version:** ≥0.29

Parse ELF binaries directly without external tools.

**Installation:**
```bash
pip install pyelftools
```

**Provides:**
- ELF header parsing
- Section and segment information
- Symbol table access
- Fallback for file type detection

### r2pipe
**Purpose:** radare2 Python interface  
**Status:** Required  
**Version:** ≥1.7.0

Python bindings for radare2 (tool itself is optional).

**Installation:**
```bash
pip install r2pipe
```

### rich
**Purpose:** Terminal text formatting  
**Status:** Required  
**Version:** ≥13.0.0

Rich text rendering for CLI and TUI output.

**Installation:**
```bash
pip install rich
```

## External Tools

### file

**Purpose:** File type identification  
**Status:** Highly recommended  
**Provides:**
- Accurate file type detection
- Architecture identification (x86, ARM, etc.)
- Bit-width detection (32/64-bit)
- Endianness information

**Without it:**
- Falls back to pyelftools (ELF only)
- Less comprehensive detection
- Limited format support

**Installation:**

**Linux:**
```bash
# Usually pre-installed
sudo apt install file       # Debian/Ubuntu
sudo yum install file       # RedHat/CentOS
sudo pacman -S file         # Arch
```

**macOS:**
```bash
# Pre-installed on macOS
# Or update via Homebrew:
brew install file
```

**Windows:**
- Included in Git Bash
- Or use WSL (Windows Subsystem for Linux)
- Scoop: `scoop install file`

**Verify:**
```bash
which file
file --version
```

**Example output:**
```
file-5.39
magic file from /usr/share/misc/magic
```

### strings

**Purpose:** Extract printable strings from binaries  
**Status:** Recommended (has fallback)  
**Provides:**
- Efficient string extraction
- Multiple encoding support (ASCII, UTF-8, UTF-16)
- Section-aware extraction

**Without it:**
- Falls back to Python implementation
- Slower on large files
- Basic ASCII-only extraction

**Installation:**

**Linux:**
```bash
# Usually pre-installed (part of binutils)
sudo apt install binutils   # Debian/Ubuntu
sudo yum install binutils   # RedHat/CentOS
```

**macOS:**
```bash
# Pre-installed
# Or via Homebrew:
brew install binutils
```

**Windows:**
- Git Bash includes it
- Or use WSL
- Native: Part of Windows SDK

**Verify:**
```bash
which strings
strings --version
```

**Usage comparison:**
```bash
# With system strings (faster)
strings /bin/ls | wc -l

# Fallback is automatic in Caspoon
```

### checksec

**Purpose:** Security feature detection  
**Status:** Optional but recommended for security analysis  
**Provides:**
- PIE status detection
- NX (No-Execute) bit status
- Stack canary detection
- RELRO (Relocation Read-Only) status
- Fortify source detection

**Without it:**
- Limited protection detection
- Manual ELF parsing fallback (incomplete)
- Less accurate results

**Installation:**

**Python package (recommended):**
```bash
pip install checksec
```

**Linux (shell script version):**
```bash
# Debian/Ubuntu (if available)
sudo apt install checksec

# Or install from source
git clone https://github.com/slimm609/checksec.sh.git
cd checksec.sh
sudo cp checksec /usr/local/bin/
```

**macOS:**
```bash
# Python version
pip install checksec

# Or shell script
brew install checksec
```

**Windows:**
- Python version works in WSL
- Native support limited

**Verify:**
```bash
which checksec
checksec --version

# Test it
checksec --file=/bin/ls
```

**Example output:**
```
PIE: Full PIE
RELRO: Full RELRO
Canary: Canary found
NX: NX enabled
```

### radare2

**Purpose:** Advanced binary analysis and disassembly  
**Status:** Optional (for deep analysis)  
**Provides:**
- Function identification and analysis
- Disassembly of functions
- Control flow graphs
- Symbol resolution
- String extraction with context
- Cross-references
- Advanced binary analysis

**Without it:**
- No function list
- No disassembly
- No advanced analysis
- R2 Analysis tab empty in TUI

**Installation:**

**Linux:**
```bash
# Debian/Ubuntu
sudo apt install radare2

# Arch
sudo pacman -S radare2

# From source (latest)
git clone https://github.com/radareorg/radare2
cd radare2
sys/install.sh
```

**macOS:**
```bash
brew install radare2
```

**Windows:**
```bash
# Via Scoop
scoop install radare2

# Or download from https://rada.re/n/radare2.html
```

**Verify:**
```bash
which radare2
r2 -v
```

**Example output:**
```
radare2 5.8.8 0 @ linux-x86-64
```

**Test integration:**
```bash
# Test r2pipe connection
python3 -c "import r2pipe; print('r2pipe working')"

# Analyze a binary
caspoon /bin/ls | jq '.raw_backend_data.r2 | keys'
```

**What r2 provides:**

**Function Analysis:**
```json
{
  "functions": [
    {
      "name": "main",
      "addr": "0x401080",
      "size": 256,
      "nbbs": 12,
      "cc": 5
    }
  ]
}
```

**Disassembly:**
```json
{
  "disassembly": {
    "main": [
      {"offset": 4198656, "opcode": "push rbp"},
      {"offset": 4198657, "opcode": "mov rbp, rsp"}
    ]
  }
}
```

**Performance note:** radare2 analysis can be slow on large binaries (10-30 seconds).

## Optional Python Features

Install via `pip install -e ".[feature_name]"` or `pip install package_name`.

### Windows PE Support

**Package:** `pefile`  
**Purpose:** Analyze Windows PE executables  
**Install:** `pip install -e ".[windows]"` or `pip install pefile`

**Provides:**
- PE header parsing
- Import/export tables (Windows DLLs)
- Resource extraction
- Windows-specific protections (ASLR, DEP, CFG)

**Without it:**
- Limited Windows binary support
- No PE-specific analysis

### Pattern Detection

**Packages:** `yara-python`, `capstone`  
**Purpose:** Pattern matching and disassembly  
**Install:** `pip install -e ".[patterns]"`

**YARA provides:**
- Signature-based detection
- Malware identification
- Custom rule matching

**Capstone provides:**
- Lightweight disassembly
- Alternative to radare2
- Multi-architecture support

### Advanced Analysis

**Package:** `scipy`  
**Purpose:** Statistical and mathematical analysis  
**Install:** `pip install -e ".[advanced]"`

**Provides:**
- Entropy analysis (packed/encrypted detection)
- Statistical anomaly detection
- Signal processing

### Graph Generation

**Package:** `networkx`  
**Purpose:** Graph visualization  
**Install:** `pip install -e ".[graphs]"`

**Provides:**
- Call graph generation
- Control flow graphs
- Dependency visualization

### Report Generation

**Package:** `jinja2`  
**Purpose:** HTML report generation  
**Install:** `pip install -e ".[reports]"`

**Provides:**
- HTML analysis reports
- Custom report templates
- Export to multiple formats

## Feature Comparison

### Basic Installation (Python only)
✅ File metadata (ELF via pyelftools)  
✅ Imports/exports (ELF)  
✅ Basic string extraction (fallback)  
❌ Accurate file type detection  
❌ Security protections (PIE, NX, etc.)  
❌ Function analysis  
❌ Disassembly

### Recommended Installation (+ file, strings, checksec)
✅ Accurate file type detection  
✅ Fast string extraction  
✅ Security protections  
✅ Multi-format support  
❌ Function analysis  
❌ Disassembly

### Full Installation (+ radare2)
✅ Everything above  
✅ Function identification  
✅ Disassembly  
✅ Control flow analysis  
✅ Advanced binary analysis

## Installation Recipes

### Minimal (CLI only, no TUI)
```bash
pip install pyelftools r2pipe rich
```

### Standard (recommended for most users)
```bash
# Python deps
pip install -e .

# System tools (Linux)
sudo apt install file binutils checksec

# Verify
caspoon --capabilities
```

### Full (everything)
```bash
# Python deps with all features
pip install -e ".[all,dev]"

# System tools
sudo apt install file binutils checksec radare2

# Verify
caspoon --capabilities
```

### Security Research
```bash
# Python with patterns
pip install -e ".[patterns,advanced]"

# Essential tools
sudo apt install checksec radare2

# Optional: Ghidra, Binary Ninja (manual install)
```

### Docker (isolated environment)
```dockerfile
FROM python:3.11-slim

RUN apt-get update && apt-get install -y \
    file \
    binutils \
    checksec \
    radare2 \
    git

WORKDIR /app
RUN git clone https://github.com/LosEvons/spoons16.git
WORKDIR /app/spoons16/caspoon
RUN pip install -e ".[all]"

ENTRYPOINT ["caspoon"]
```

## Tool Alternatives

### Instead of radare2

**Binary Ninja** (commercial):
- More user-friendly
- Better decompilation
- Plugin via BN API

**Ghidra** (free, NSA):
- More features than r2
- GUI-focused
- Can be scripted

**angr** (Python):
- Symbolic execution
- Program analysis framework
- Python-native

**Note:** Caspoon currently only integrates radare2. Other backends could be added via the modular architecture.

## Troubleshooting

### checksec not found
```bash
# Try Python version
pip install checksec

# Verify
python3 -m checksec /bin/ls
```

### radare2 old version
```bash
# Check version
r2 -v

# Upgrade (Linux)
sudo apt remove radare2
git clone https://github.com/radareorg/radare2
cd radare2
sys/install.sh
```

### r2pipe connection issues
```bash
# Test r2pipe
python3 -c "import r2pipe; r = r2pipe.open('/bin/ls'); print(r.cmd('i'))"

# Reinstall if broken
pip uninstall r2pipe
pip install r2pipe
```

## Next Steps

- **[Installation](Installation)** - Setup guide
- **[Getting Started](Getting-Started)** - Usage examples
- **[Analysis Features](Analysis-Features)** - What each tool detects
- **[Troubleshooting](Troubleshooting)** - Common issues
