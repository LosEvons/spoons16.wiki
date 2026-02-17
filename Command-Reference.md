# Command Reference — CLI quick commands 🏷️

Run the primary commands below; use `--help` for full options.

```
# Show CLI help
caspoon --help

# Analyze a binary and output JSON
caspoon /path/to/binary > report.json

# Start interactive TUI (optional binary path)
caspoon --ui [path]
```

Programmatic usage (example)

```python
from caspoon.core.runner import ReconRunner
runner = ReconRunner()
report = runner.run('/path/to/binary')
print(report.arch, report.protections)
```

Notes:
- Default output is JSON for automation; use `--ui` for interactive exploration.
- Consult `caspoon/docs/guides/tui-user-guide.md` for TUI controls and shortcuts.
