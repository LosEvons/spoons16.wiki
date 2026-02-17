# Installation

This guide covers installing Caspoon on Linux, macOS, and Windows.

## Prerequisites

- **Python 3.10 or higher**
- **pip** (Python package manager)
- **Git** (for cloning the repository)

Check your Python version:
```bash
python --version
# or
python3 --version
```

## Basic Installation

### 1. Clone the Repository

```bash
git clone https://github.com/LosEvons/spoons16.git
cd spoons16/caspoon
```

### 2. Install Caspoon

**For users (basic functionality):**
```bash
pip install -e .
```

**For development (includes testing tools):**
```bash
pip install -e ".[dev]"
```

### 3. Verify Installation

```bash
caspoon --help
```

You should see the usage information displayed.

## Optional Dependencies

Caspoon works with just the core dependencies, but external tools enable enhanced analysis.

### External Tools

**Linux (Debian/Ubuntu):**
```bash
# File type detection (usually pre-installed)
sudo apt install file

# String extraction (usually pre-installed)
sudo apt install binutils

# Security features detection
sudo apt install checksec
# Or: pip install checksec

# Advanced disassembly
sudo apt install radare2
```

**macOS (Homebrew):**
```bash
brew install file
brew install binutils
brew install radare2

# checksec (install via pip)
pip install checksec
```

**Windows:**
- Install [radare2](https://rada.re/n/radare2.html)
- `file` and `strings` equivalents are available through WSL or Git Bash
- For native Windows: install via [Scoop](https://scoop.sh/) or [Chocolatey](https://chocolatey.org/)

### Optional Python Features

Install specific feature sets:

```bash
# Windows PE file support
pip install -e ".[windows]"

# Pattern detection (YARA, Capstone)
pip install -e ".[patterns]"

# Advanced analysis (scipy)
pip install -e ".[advanced]"

# Graph generation (NetworkX)
pip install -e ".[graphs]"

# Report generation (Jinja2)
pip install -e ".[reports]"

# Everything
pip install -e ".[all]"
```

## Verifying Optional Features

Check which optional features are available:

```bash
caspoon --capabilities
```

This displays:
- Installed external tools
- Available Python optional dependencies
- Missing features and how to enable them

## Troubleshooting

### Python Version Issues

**Error:** `Python 3.10 or higher required`

**Solution:** Upgrade Python:
```bash
# Linux/macOS
sudo apt install python3.10  # or python3.11, python3.12
# or use pyenv: pyenv install 3.10

# macOS (Homebrew)
brew install python@3.10

# Windows: Download from python.org
```

### Missing Dependencies

**Error:** `ModuleNotFoundError: No module named 'textual'`

**Solution:** Install dependencies:
```bash
cd spoons16/caspoon
pip install -e .
```

### Permission Errors

**Error:** `PermissionError: [Errno 13] Permission denied`

**Solution:** Use user installation:
```bash
pip install --user -e .
```

### radare2 Not Found

**Error:** Analysis incomplete, missing r2 data

**Solution:** This is expected if radare2 isn't installed. Install it:
```bash
# Linux
sudo apt install radare2

# macOS
brew install radare2

# Or build from source: https://rada.re/n/
```

### checksec Not Found

**Error:** Protection analysis incomplete

**Solution:** Install checksec:
```bash
pip install checksec
# or
sudo apt install checksec  # Linux only
```

## Updating Caspoon

To get the latest version:

```bash
cd spoons16
git pull origin main
cd caspoon
pip install -e .  # Reinstall if dependencies changed
```

## Uninstalling

```bash
pip uninstall caspoon
```

To completely remove:
```bash
rm -rf spoons16/  # Delete cloned repository
```

## Next Steps

- **[Getting Started](Getting-Started)** - Learn basic usage
- **[External Tools](External-Tools)** - Understand what each tool provides
- **[Troubleshooting](Troubleshooting)** - More solutions to common issues
