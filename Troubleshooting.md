# Troubleshooting

Common issues and solutions when using Caspoon.

## Installation Issues

### "Python 3.10 or higher required"

**Symptom:**
```
Error: Caspoon requires Python 3.10 or higher
```

**Solution:**

Check your Python version:
```bash
python --version
# or
python3 --version
```

Install Python 3.10+:

**Linux:**
```bash
# Debian/Ubuntu
sudo apt install python3.10

# Or use deadsnakes PPA for latest versions
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.11

# Arch
sudo pacman -S python
```

**macOS:**
```bash
# Homebrew
brew install python@3.10

# Or use pyenv
brew install pyenv
pyenv install 3.10.0
pyenv global 3.10.0
```

**Windows:**
- Download from https://www.python.org/downloads/
- Use Microsoft Store
- Or use `pyenv-win`

### "ModuleNotFoundError: No module named 'textual'"

**Symptom:**
```
ModuleNotFoundError: No module named 'textual'
```

**Cause:** Dependencies not installed

**Solution:**
```bash
cd spoons16/caspoon
pip install -e .

# Or for development:
pip install -e ".[dev]"
```

If still failing:
```bash
# Upgrade pip
pip install --upgrade pip

# Install explicitly
pip install textual pyelftools r2pipe rich

# Verify
pip list | grep textual
```

### "Permission denied" during installation

**Symptom:**
```
PermissionError: [Errno 13] Permission denied
```

**Solution:**

**Option 1:** User installation (recommended):
```bash
pip install --user -e .
```

**Option 2:** Virtual environment (best practice):
```bash
# Create venv
python -m venv venv

# Activate
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install
pip install -e .
```

**Option 3:** Use sudo (not recommended):
```bash
sudo pip install -e .
```

### "command not found: caspoon"

**Symptom:**
```bash
$ caspoon
caspoon: command not found
```

**Cause:** Installation incomplete or PATH issue

**Solution:**

**Option 1:** Use Python module syntax:
```bash
python -m caspoon /path/to/binary
python -m caspoon --ui
```

**Option 2:** Check PATH:
```bash
# Find where pip installed the script
pip show caspoon | grep Location

# Add to PATH (Linux/macOS)
export PATH="$HOME/.local/bin:$PATH"
# Add to ~/.bashrc or ~/.zshrc to make permanent

# Windows: Add to PATH via System Properties
```

**Option 3:** Reinstall:
```bash
pip uninstall caspoon
pip install -e .
```

## Analysis Issues

### "File does not exist" error

**Symptom:**
```
Error: File does not exist: /path/to/binary
```

**Solutions:**

1. **Check path is correct:**
```bash
ls -l /path/to/binary
```

2. **Use absolute path:**
```bash
caspoon /absolute/path/to/binary
# Instead of
caspoon ./relative/path
```

3. **Check permissions:**
```bash
# File must be readable
chmod +r /path/to/binary
```

### "Path is not a file" error

**Symptom:**
```
Error: Path is not a file: /path/to/directory
```

**Cause:** Provided a directory instead of a file

**Solution:**
```bash
# Analyze a specific file, not a directory
caspoon /path/to/directory/binary

# To analyze all files in a directory:
for file in /path/to/directory/*; do
  if [ -f "$file" ]; then
    caspoon "$file"
  fi
done
```

### "File is not readable" error

**Symptom:**
```
Error: File is not readable
```

**Solutions:**

1. **Check permissions:**
```bash
ls -l /path/to/binary
```

2. **Add read permission:**
```bash
chmod +r /path/to/binary
```

3. **Run as appropriate user:**
```bash
# If file is owned by root
sudo caspoon /path/to/binary
```

### Analysis hangs or takes too long

**Symptom:** Analysis runs for minutes without completing

**Causes:**
- Large binary (>100 MB)
- radare2 deep analysis on complex binary
- Binary triggers edge case in analysis

**Solutions:**

1. **Check progress** - Look at console output for which step is slow

2. **Cancel with Ctrl+C** (CLI) or **Escape** (TUI)

3. **Try without radare2:**
```bash
# Currently no flag to disable, but you can:
# 1. Uninstall radare2 temporarily
# 2. Analyze with timeout
timeout 30 caspoon /path/to/binary
```

4. **Analyze in parts:**
```python
from caspoon.core.runner import ReconRunner
from caspoon.recon.file_info import FileInfoRecon
from caspoon.recon.protections import ProtectionsRecon

# Run only fast modules
runner = ReconRunner()
runner.steps = [FileInfoRecon(), ProtectionsRecon()]
report = runner.run("/path/to/binary")
```

### JSON parsing error

**Symptom:**
```bash
$ caspoon /bin/ls | jq .
parse error: Invalid JSON
```

**Causes:**
- Error messages mixing with JSON output
- Binary analysis failed

**Solutions:**

1. **Check stderr:**
```bash
caspoon /path/to/binary 2>&1 | less
```

2. **Suppress errors:**
```bash
caspoon /path/to/binary 2>/dev/null | jq .
```

3. **Verify JSON manually:**
```bash
caspoon /path/to/binary > output.json
cat output.json
```

## TUI Issues

### TUI won't start

**Symptom:**
```bash
$ caspoon --ui
Error: ...
```

**Solutions:**

1. **Check Textual is installed:**
```bash
pip install textual
python -c "import textual; print(textual.__version__)"
```

2. **Try different terminal:**
- Linux: kitty, alacritty, gnome-terminal
- macOS: iTerm2, Alacritty
- Windows: Windows Terminal (recommended)

3. **Check terminal compatibility:**
```bash
echo $TERM
# Should show: xterm-256color or similar
```

### Garbled or missing display

**Symptom:** TUI displays incorrectly, missing characters, or garbled text

**Causes:**
- Terminal doesn't support 256 colors
- Font missing Unicode characters
- Terminal too small

**Solutions:**

1. **Enable 256 colors:**
```bash
export TERM=xterm-256color
caspoon --ui
```

2. **Use compatible font:**
- Fira Code
- JetBrains Mono
- Source Code Pro
- Cascadia Code

3. **Resize terminal:**
```bash
# Minimum size: 80 columns x 24 rows
# Recommended: 120x40 or larger
```

4. **Try different terminal emulator** (see above)

### Keyboard shortcuts not working

**Symptom:** Pressing Ctrl+P, Ctrl+Q does nothing

**Causes:**
- Terminal intercepts shortcuts
- Non-standard terminal

**Solutions:**

1. **Check terminal settings** - Some terminals remap Ctrl keys

2. **Use alternative methods:**
   - Type `:quit` in command palette (if it opens)
   - Close terminal window

3. **Try different shortcuts:**
   - Some terminals use Command instead of Ctrl (macOS)

4. **Switch terminal emulators**

### TUI freezes during analysis

**Symptom:** TUI becomes unresponsive during analysis

**Cause:** Analysis step taking longer than expected

**Solutions:**

1. **Wait** - Check footer for progress indicator

2. **Press Escape** - Cancel analysis

3. **Force quit:**
```bash
# Ctrl+C in terminal (may need multiple presses)
# Or kill process:
pkill -f "caspoon --ui"
```

## External Tool Issues

### "radare2 not found"

**Symptom:** R2 Analysis tab shows "radare2 not available"

**Solutions:**

1. **Install radare2:**
```bash
# Linux
sudo apt install radare2

# macOS
brew install radare2

# Or from source
git clone https://github.com/radareorg/radare2
cd radare2
sys/install.sh
```

2. **Verify installation:**
```bash
which radare2
r2 -v
```

3. **Check PATH:**
```bash
echo $PATH | grep radare2
```

4. **Reinstall r2pipe:**
```bash
pip uninstall r2pipe
pip install r2pipe
```

### "checksec not found"

**Symptom:** Protection analysis incomplete or shows "unknown"

**Solutions:**

1. **Install checksec:**
```bash
# Via pip (recommended)
pip install checksec

# Via apt (Linux)
sudo apt install checksec

# Manual
git clone https://github.com/slimm609/checksec.sh
cd checksec.sh
sudo cp checksec /usr/local/bin/
```

2. **Verify:**
```bash
which checksec
checksec --help
```

### radare2 timeout or error

**Symptom:**
```
Analysis failed: radare2 timeout
```

**Causes:**
- Binary is very large or complex
- radare2 bug triggered
- Corrupted binary

**Solutions:**

1. **Try manual analysis:**
```bash
r2 -A /path/to/binary
# If this hangs, the binary is problematic
```

2. **Skip r2 analysis** (temporarily uninstall):
```bash
pip uninstall r2pipe
caspoon /path/to/binary  # Will skip r2 analysis
pip install r2pipe  # Reinstall when needed
```

3. **Update radare2:**
```bash
# Get latest version
git clone https://github.com/radareorg/radare2
cd radare2
sys/install.sh
```

## Platform-Specific Issues

### Windows: "command not found"

**Symptom:** Commands like `file`, `strings` not found on Windows

**Solutions:**

**Option 1:** Use WSL (Windows Subsystem for Linux):
```bash
# Install WSL2
wsl --install

# Install Caspoon in WSL
wsl
cd /mnt/c/path/to/project
pip install -e .
```

**Option 2:** Install tools via package managers:
```bash
# Scoop
scoop install file strings radare2

# Chocolatey
choco install radare2
```

**Option 3:** Git Bash (includes some tools)

### macOS: Permission denied on system binaries

**Symptom:**
```
Error: Permission denied: /usr/bin/ls
```

**Cause:** System Integrity Protection (SIP)

**Solution:**

Copy to user directory:
```bash
cp /usr/bin/ls ~/test_binary
caspoon ~/test_binary
```

### Linux: Shared library errors

**Symptom:**
```
error while loading shared libraries: libr_core.so
```

**Cause:** radare2 libraries not in LD_LIBRARY_PATH

**Solution:**
```bash
# Find library path
find /usr -name "libr_core.so*" 2>/dev/null

# Add to LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

# Or reinstall radare2
sudo apt remove radare2
sudo apt install radare2
```

## Performance Issues

### Slow analysis

**Expected times:**
- Small binary (<1 MB): <1 second
- Medium binary (1-10 MB): 1-5 seconds
- Large binary (>10 MB): 5-30 seconds
- Very large (>50 MB): 30+ seconds

**If slower:**

1. **Check which step is slow:**
```bash
# Add verbose logging (future feature)
# Current: check console in TUI
```

2. **radare2 is usually slowest** - Consider skipping for batch analysis

3. **Use CLI for batch processing** - TUI has overhead

4. **Parallel processing:**
```bash
# GNU parallel
parallel -j 4 caspoon {} ::: binary1 binary2 binary3

# xargs
find /usr/bin -type f | xargs -P 4 -I {} caspoon {}
```

### High memory usage

**Symptom:** System slows down, high RAM usage

**Causes:**
- Very large binary
- radare2 deep analysis
- Multiple concurrent analyses

**Solutions:**

1. **Limit concurrent analyses:**
```bash
# Use -P1 for sequential
find /usr/bin -type f | xargs -P1 -I {} caspoon {}
```

2. **Increase swap space** (Linux)

3. **Close other applications**

4. **Use smaller binaries for testing**

## Getting More Help

### Enable Debug Logging

```python
import logging
logging.basicConfig(level=logging.DEBUG)

from caspoon.core.runner import ReconRunner
runner = ReconRunner()
report = runner.run("/path/to/binary")
```

### Check Capabilities

```bash
caspoon --capabilities
```

This shows:
- Which external tools are found
- Which Python features are available
- Installation suggestions for missing components

### Verify Installation

```bash
# Check Python version
python --version

# Check installed packages
pip list | grep -E "caspoon|textual|elftools|r2pipe"

# Check external tools
which file strings checksec radare2

# Run tests
cd spoons16/caspoon
pytest -m "not slow"
```

### Report Issues

If you've tried these solutions and still have issues:

1. **Check existing issues:** https://github.com/LosEvons/spoons16/issues

2. **Create new issue with:**
   - Caspoon version: `pip show caspoon`
   - Python version: `python --version`
   - OS and version
   - Complete error message
   - Steps to reproduce
   - Output of `caspoon --capabilities`

3. **Include minimal example:**
```bash
# What binary triggers the issue?
caspoon /bin/ls  # Works
caspoon /path/to/problem  # Fails with error XYZ
```

## Common Mistakes

### Analyzing directory instead of file

❌ **Wrong:**
```bash
caspoon /usr/bin/
```

✅ **Correct:**
```bash
caspoon /usr/bin/ls
```

### Using relative paths

❌ **Can cause issues:**
```bash
caspoon ./binary
```

✅ **More reliable:**
```bash
caspoon /absolute/path/to/binary
# or
caspoon $(pwd)/binary
```

### Forgetting to activate venv

❌ **Wrong:**
```bash
# Install in venv
python -m venv venv
pip install -e .

# Later, in new shell
caspoon /bin/ls  # command not found!
```

✅ **Correct:**
```bash
source venv/bin/activate  # Linux/macOS
# or
venv\Scripts\activate  # Windows

caspoon /bin/ls  # Works!
```

### Piping errors to /dev/null silently

❌ **Hides problems:**
```bash
caspoon /bad/path 2>/dev/null | jq .
# Empty output, no idea what failed
```

✅ **Better:**
```bash
# Check stderr separately
caspoon /bad/path 2>&1 | tee output.log | jq .

# Or check exit code
if caspoon /path/to/binary > output.json 2>error.log; then
  echo "Success"
else
  echo "Failed:"
  cat error.log
fi
```

## Quick Fixes Summary

| Issue | Quick Fix |
|-------|-----------|
| Command not found | `python -m caspoon` instead of `caspoon` |
| Missing dependencies | `pip install -e ".[dev]"` |
| radare2 not found | `sudo apt install radare2` or skip R2 analysis |
| TUI display issues | `export TERM=xterm-256color` |
| Slow analysis | Cancel and try CLI mode |
| JSON parsing error | Check stderr: `caspoon /path 2>&1 \| less` |
| Permission denied | `chmod +r /path/to/binary` |

## Next Steps

- **[Installation](Installation)** - Detailed installation guide
- **[Getting Started](Getting-Started)** - Basic usage
- **[External Tools](External-Tools)** - Tool-specific details
- **[Command Reference](Command-Reference)** - All options
