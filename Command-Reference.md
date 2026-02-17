# Command Reference

Complete reference for Caspoon CLI options and usage.

## Basic Syntax

```bash
caspoon [OPTIONS] [BINARY_PATH]
```

## Command Modes

### Analysis Mode (Default)

```bash
caspoon /path/to/binary
```

Outputs JSON to stdout.

### TUI Mode

```bash
caspoon --ui
```

Interactive interface with keyboard navigation.

### Capabilities Check

```bash
caspoon --capabilities
```

Shows installed tools and available features.

## Command-Line Options

| Option | Description | Example |
|--------|-------------|---------|
| `--ui` | Launch TUI mode | `caspoon --ui` |
| `--capabilities` | Show available features | `caspoon --capabilities` |
| `--help` | Display usage information | `caspoon --help` |

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Analysis error (invalid file, missing dependencies, etc.) |

## Usage Examples

**Save output:** `caspoon /bin/ls > report.json`

**With jq:** `caspoon /bin/cat | jq .`

**Batch processing:** Use shell loops or `parallel`/`xargs` for multiple files.

**Extract fields:** Pipe to `jq '.imports'` or similar.

## Input Validation

Caspoon validates input paths automatically:

- ✅ File must exist
- ✅ Path must point to a file (not directory)
- ✅ File must be readable

**Invalid inputs:**
```bash
# Non-existent file
$ caspoon /does/not/exist
Error: File does not exist

# Directory instead of file
$ caspoon /usr/bin/
Error: Path is not a file

# Unreadable file
$ caspoon /root/restricted
Error: File is not readable
```

## Environment Variables

### Logging Level

Control log verbosity:

```bash
# Quiet (errors only)
export CASPOON_LOG_LEVEL=ERROR
caspoon /bin/ls

# Verbose (debug info)
export CASPOON_LOG_LEVEL=DEBUG
caspoon /bin/ls
```

### Backend Timeouts

Set timeouts for external tools (future):

```bash
export CASPOON_R2_TIMEOUT=30  # seconds
export CASPOON_CHECKSEC_TIMEOUT=10
```

## Integration with Other Tools

**jq:** Filter and format JSON output.

**grep:** Search within results.

**docker:** Run in containers for isolation.

**parallel/xargs:** Process multiple binaries concurrently.

## Scripting Examples

Shell and Python scripts can automate batch analysis. Loop through files, run `caspoon`, and parse JSON output with your language's JSON library.

## Performance Considerations

### Analysis Speed

Typical analysis times:
- Small binary (<1 MB): <1 second
- Medium binary (1-10 MB): 1-5 seconds
- Large binary (>10 MB): 5-30 seconds

**Factors affecting speed:**
- Binary size
- radare2 analysis depth
- External tool availability
- System resources

### Optimization Tips

```bash
# Skip slow backends (if needed)
# Note: Currently not configurable, but filters can be applied to output

# Process multiple files in parallel
find /usr/bin -type f | xargs -P 4 -I {} caspoon {} > /dev/null

# Use GNU parallel for better control
parallel -j 4 caspoon {} ::: /usr/bin/*
```

## Troubleshooting

### Command Not Found

```bash
$ caspoon: command not found
```

**Solution:**
```bash
# Ensure caspoon is installed
pip install -e .

# Or use python module syntax
python -m caspoon /path/to/binary
```

### Permission Denied

```bash
$ caspoon /path/to/binary
Error: File is not readable
```

**Solution:**
```bash
# Check file permissions
ls -l /path/to/binary

# Run with appropriate permissions
sudo caspoon /path/to/binary  # If necessary
```

### JSON Parse Error

```bash
$ caspoon /bin/ls | jq .
parse error: Invalid JSON
```

**Solution:**
- Check stderr for error messages: `caspoon /bin/ls 2>&1`
- Verify binary is readable and valid
- Ensure no log output mixing with JSON (should not happen in CLI mode)

## Next Steps

- **[Getting Started](Getting-Started)** - Usage patterns and examples
- **[Output Format](Output-Format)** - Understanding JSON structure
- **[TUI Guide](TUI-Guide)** - Interactive interface reference
