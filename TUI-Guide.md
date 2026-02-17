# TUI Guide

The **Caspoon TUI** (Terminal User Interface) provides an interactive way to explore binary analysis results. Built with the Textual framework, it offers a keyboard-driven, responsive experience.

## Launching the TUI

```bash
# Start TUI
caspoon --ui

# Or pre-load a binary
caspoon --ui /path/to/binary
```

## Interface Layout

### Main Components

```
┌─────────────────────────────────────────────────────────┐
│ Caspoon Reverse Engineering Toolkit                     │ ← Header
├─────────────────────────────────────────────────────────┤
│ Enter binary path: [/path/to/binary          ] [Enter] │ ← Input
├──┬──────────────────────────────────────────────────────┤
│S │ Overview | Protections | Strings | I/E | R2         │ ← Tabs
│i │┌───────────────────────────────────────────────────┐ │
│d ││                                                   │ │
│e ││  Content Area (selected tab's view)              │ │ ← Content
│b ││                                                   │ │
│a │└───────────────────────────────────────────────────┘ │
│r │                                                      │
├──┴──────────────────────────────────────────────────────┤
│ Status: Ready                         | [F1] Help      │ ← Footer
└─────────────────────────────────────────────────────────┘
```

**Optional Panels:**
- **Sidebar** (Ctrl+B) - Function explorer, file tree
- **Details Panel** (Ctrl+D) - Extended information for selected items
- **Console** (Ctrl+J) - Log messages and debug output

## Keyboard Shortcuts

### Essential

| Key | Action |
|-----|--------|
| `Ctrl+P` | Open command palette (fuzzy search all commands) |
| `Ctrl+Q` | Quit application |
| `F1` | Show help |
| `F5` | Focus path input (start new analysis) |
| `Escape` | Cancel running analysis |

### Tab Navigation

| Key | Action |
|-----|--------|
| `1` | Switch to Overview tab |
| `2` | Switch to Protections tab |
| `3` | Switch to Strings tab |
| `4` | Switch to Imports/Exports tab |
| `5` | Switch to R2 Analysis tab |
| `Tab` | Next tab |
| `Shift+Tab` | Previous tab |

### Panels

| Key | Action |
|-----|--------|
| `Ctrl+B` | Toggle sidebar |
| `Ctrl+D` | Toggle details panel |
| `Ctrl+J` | Toggle console |

### View Actions

| Key | Action |
|-----|--------|
| `/` | Focus filter input (when available) |
| `Ctrl+Shift+F` | Clear filter |
| `Ctrl+R` | Reload current binary |
| `↑` `↓` | Navigate lists |
| `Enter` | Select/activate item |

## Tabs and Views

### 1. Overview Tab

Displays high-level binary metadata:

- **File path** and size
- **Architecture** (x86, x64, ARM, etc.)
- **Bit width** (32-bit, 64-bit)
- **File type** (ELF, PE, etc.)
- **Stripped status** (symbols present/removed)
- **Quick stats** (imports count, strings count, etc.)

**Use case:** Quick reconnaissance of an unknown binary

### 2. Protections Tab

Security hardening features:

- **PIE** (Position Independent Executable)
  - `full` - Full ASLR support
  - `partial` - DSO (Dynamic Shared Object)
  - `none` - No PIE
  
- **NX** (No-Execute)
  - `true` - Stack is non-executable
  - `false` - Stack is executable
  
- **Stack Canary**
  - `true` - Stack overflow protection enabled
  - `false` - No stack protection
  
- **RELRO** (Relocation Read-Only)
  - `full` - Full RELRO (all relocations read-only)
  - `partial` - Partial RELRO (PLT still writable)
  - `none` - No RELRO

**Visual indicators:**
- ✅ Green = Protection enabled
- ⚠️ Yellow = Partial protection
- ❌ Red = No protection

**Use case:** Security assessment, hardening validation

### 3. Strings Tab

Extracted printable strings from the binary:

- **List view** with line numbers
- **Filter** to search for specific strings
- **Context** (which section the string was found in)

**Common uses:**
- Find hardcoded credentials (`password`, `apikey`)
- Identify URLs and domains
- Discover error messages and functionality clues
- Find debug strings

**Tips:**
- Press `/` to activate filter
- Search for: `http://`, `www.`, `error`, `debug`, `password`, `api`, `sql`

### 4. Imports/Exports Tab

Dynamic symbols and function references:

**Imports** - Functions the binary uses from libraries:
- Function name
- Library source (if available)
- Type (function, variable, weak symbol)

**Exports** - Functions the binary provides:
- Function name
- Address (if known)
- Visibility (global, local)

**Use case:**
- Identify capabilities (network: `socket`, `connect`; file: `fopen`, `read`)
- Find vulnerable functions (`strcpy`, `gets`, `system`)
- Understand dependencies

### 5. R2 Analysis Tab

Advanced analysis from radare2 (if installed):

- **Function list** with addresses and names
- **Disassembly** of selected functions
- **Call graphs** (if available)
- **Entry point** disassembly

**Features:**
- Syntax-highlighted assembly
- Function navigation
- Cross-references
- Symbol resolution

**Requires:** radare2 installed (`sudo apt install radare2`)

**Use case:** Deep reverse engineering, vulnerability research

## Command Palette

Press **Ctrl+P** to open the command palette - a fuzzy-search interface for all available commands.

**Features:**
- **Fuzzy search** - Type partial matches (`swover` finds "Switch to Overview")
- **Keyboard navigation** - Arrow keys to select, Enter to execute
- **Categorized** - Commands grouped by type (File, View, Analysis, etc.)
- **Shortcuts shown** - Displays keyboard shortcut for each command

**Example searches:**
- `quit` → Quit Application
- `over` → Show Overview
- `string` → Show Strings
- `reload` → Reload Binary

## Workflow Examples

### Initial Binary Reconnaissance

1. **Launch TUI:** `caspoon --ui`
2. **Load binary:** Enter path, press Enter
3. **Check Overview (1):** Identify architecture, bit-width
4. **Review Protections (2):** Assess security posture
5. **Scan Strings (3):** Press `/`, search for interesting patterns
6. **Check Imports (4):** Understand capabilities

### Security Audit

1. Load binary in TUI
2. **Protections tab (2):**
   - Verify PIE is enabled
   - Check NX is true
   - Confirm stack canary present
   - Ensure full RELRO
3. **Imports tab (4):**
   - Look for unsafe functions: `strcpy`, `gets`, `sprintf`
   - Check for security APIs: `prctl`, `seccomp`
4. **Strings tab (3):**
   - Search for credentials, API keys
   - Find hardcoded paths

### Reverse Engineering Session

1. Load target binary
2. **Overview (1):** Note architecture and stripped status
3. **R2 Analysis (5):** 
   - Review function list
   - Select `main` or entry point
   - Study disassembly
4. **Imports (4):** Identify library calls
5. **Strings (3):** Find debug messages, error strings
6. Toggle **Sidebar (Ctrl+B)** for function navigation
7. Use **Console (Ctrl+J)** to log findings

### Batch Comparison

Compare multiple binaries by loading them sequentially:

1. Load binary A, take notes (mental or external)
2. **Protections tab:** Screenshot or note security features
3. **Ctrl+R** or **F5:** Load binary B
4. Compare protection levels
5. Switch tabs to compare imports, strings, etc.

## Tips and Tricks

### Efficient Navigation

- **Number keys are fastest:** Press `3` immediately for Strings tab
- **Command palette for discovery:** Explore with Ctrl+P when learning
- **Tab/Shift+Tab:** Quick cycling through views

### Finding Interesting Data

**In Strings (Tab 3):**
```
/password    → Find password references
/http        → Find URLs
/error       → Find error messages
/.so         → Find library references
/GLIBC       → Find libc version info
```

**In Imports (Tab 4):**
- Look for network functions: `socket`, `connect`, `send`, `recv`
- File operations: `open`, `read`, `write`, `fopen`
- Process spawning: `exec`, `system`, `fork`
- Crypto: `AES`, `RSA`, `SHA`, `MD5`, `encrypt`

### Performance

- **Large binaries** may take 10-30 seconds to analyze
- **Progress indicator** shows analysis status in footer
- **Cancel with Escape** if analysis hangs
- **R2 analysis** is slowest (disable radare2 if not needed)

### Console Usage

Toggle console (Ctrl+J) to see:
- Analysis progress messages
- Error details
- Selected function info
- Debug logging

**Console levels:**
- 🔵 `info` - General information
- 🟡 `warning` - Non-fatal issues
- 🔴 `error` - Analysis failures
- 🟢 `success` - Completed operations
- 🔍 `debug` - Detailed traces

## Troubleshooting

### Binary Won't Load

**Symptom:** Error message after entering path

**Solutions:**
- Verify file exists and path is correct
- Check file permissions (must be readable)
- Ensure it's a binary file, not a script
- Try absolute path instead of relative

### Missing R2 Analysis Tab Data

**Symptom:** R2 tab is empty or shows errors

**Cause:** radare2 not installed or not in PATH

**Solutions:**
```bash
# Install radare2
sudo apt install radare2

# Verify installation
which radare2
r2 -v

# Check capabilities
caspoon --capabilities
```

### Slow Analysis

**Symptom:** Analysis takes >30 seconds

**Causes:**
- Very large binary (>100 MB)
- Complex binary with many functions
- radare2 deep analysis

**Solutions:**
- Wait for completion (check console for progress)
- Cancel with Escape and retry
- Analyze with CLI instead: `caspoon /path/to/binary | jq .`

### TUI Rendering Issues

**Symptom:** Garbled display, missing characters

**Causes:**
- Terminal doesn't support 256 colors
- Font missing Unicode characters
- Terminal too small

**Solutions:**
```bash
# Check terminal colors
echo $TERM  # Should be xterm-256color or similar

# Set explicitly
export TERM=xterm-256color

# Resize terminal (minimum: 80x24)
```

### Keyboard Shortcuts Not Working

**Symptom:** Ctrl+P, Ctrl+Q don't work

**Cause:** Terminal intercepts shortcuts

**Solutions:**
- Check terminal preferences/settings
- Use alternative: Type `:quit` in command palette
- Try different terminal (kitty, alacritty, gnome-terminal)

## Customization

### Color Scheme

Caspoon uses your terminal's color scheme. For best experience:

- **Dark themes:** Most Textual apps look best on dark backgrounds
- **256-color support:** Enable in terminal settings
- **Font:** Use monospace with good Unicode support (Fira Code, JetBrains Mono)

### Terminal Recommendations

**Best experience:**
- **Linux:** kitty, alacritty, gnome-terminal
- **macOS:** iTerm2, Alacritty, Warp
- **Windows:** Windows Terminal, WSL2 with above terminals

## Advanced Features

### Sidebar (Ctrl+B)

When enabled, shows:
- **Function Explorer** - Navigate radare2 functions
- **File Tree** - Explore binary sections
- **Bookmarks** - Save interesting addresses

### Details Panel (Ctrl+D)

Shows extended information for selected item:
- **In Strings:** Hex dump, context, cross-references
- **In Imports:** Function prototype, documentation links
- **In Functions:** Disassembly, call graph, xrefs

### Console (Ctrl+J)

Development and debugging panel:
- Real-time analysis progress
- Error details
- Selected item information
- Command history

## Next Steps

- **[Analysis Features](Analysis-Features)** - Understand what each field means
- **[Command Reference](Command-Reference)** - CLI alternatives
- **[Output Format](Output-Format)** - JSON structure for programmatic use
- **[Troubleshooting](Troubleshooting)** - More solutions
