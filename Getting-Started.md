# Getting Started

This guide walks you through your first binary analysis with Caspoon.

## Quick Start

```bash
# Analyze a binary
caspoon /bin/ls

# Interactive mode
caspoon --ui
```

### Command-Line Mode

Outputs JSON report to stdout. Save with `> report.json` or pipe to `jq` for formatting.

### Interactive TUI Mode

Provides tabbed views for Overview, Protections, Strings, Imports/Exports, and R2 Analysis. Enter binary path and press Enter to analyze.

See **[TUI Guide](TUI-Guide)** for detailed usage.

## Understanding the Output

JSON structure includes: path, architecture, bit-width, file type, protections (PIE/NX/canary/RELRO), strings, imports, exports, and optional radare2 analysis.

See **[Output Format](Output-Format)** for complete structure.

## Basic Usage Patterns

**Batch analysis:** Use shell loops with `for binary in /path/*` to analyze multiple files.

**Filtering:** Pipe output to `jq` with filters like `.protections.pie == "none"` or `.stripped == true`.

**Extract specific data:** Use `jq '.imports'`, `jq '.strings'`, or `jq '.protections'`.

## Programmatic Usage

```python
from caspoon.core.runner import ReconRunner

runner = ReconRunner()
report = runner.run("/path/to/binary")

# Access: report.arch, report.bits, report.protections.pie, etc.
```

For batch analysis, loop through files and collect reports into a list.

## Common Workflows

**Security Audit:** Filter for binaries without protections using `jq 'select(.protections.canary == false)'`.

**Reverse Engineering:** Extract functions with `.raw_backend_data.r2.functions`, search strings with `select(contains("password"))`.

**Malware Analysis:** Analyze suspicious files and filter for indicators like specific strings or imported functions.

## Best Practices

**Safety:** Run in isolated environments (VMs, containers). Never execute analyzed binaries.

**Performance:** Use CLI for batch processing. Filter with `jq` early. Cache JSON results.

**Large files:** Files over 100 MB may take longer. Consider timeouts for automated pipelines.

## Next Steps

- **[Command Reference](Command-Reference)** - All CLI options
- **[TUI Guide](TUI-Guide)** - Interactive interface features
- **[Analysis Features](Analysis-Features)** - Understand what each field means
- **[Output Format](Output-Format)** - Complete JSON structure reference
