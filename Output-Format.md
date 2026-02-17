# Output Format

Caspoon outputs analysis results as JSON. This reference documents the complete structure.

## Top-Level Structure

```json
{
  "path": "/path/to/binary",
  "arch": "x86-64",
  "bits": 64,
  "file_type": "ELF",
  "stripped": false,
  "protections": { ... },
  "strings": [ ... ],
  "imports": [ ... ],
  "exports": [ ... ],
  "raw_backend_data": { ... }
}
```

## Field Reference

**path** (string) - Absolute path to analyzed binary

**arch** (string) - CPU architecture: `x86-64`, `ARM`, `AArch64`, etc.

**bits** (integer) - 32 or 64

**file_type** (string) - `ELF`, `PE`, `Mach-O`, etc.

**stripped** (boolean) - Whether debug symbols are removed

### Protections Object

```json
"protections": {
  "pie": "full",      // "full", "partial", "none"
  "nx": true,         // boolean
  "canary": true,     // boolean
  "relro": "full"     // "full", "partial", "none"
}
```

### Arrays

**strings** - Array of printable strings (minimum 4 characters)

**imports** - Array of imported function names

**exports** - Array of exported function names

### Raw Backend Data

Optional backend-specific analysis stored in `raw_backend_data.r2` (radare2) or other backend keys.

## radare2 Backend

When radare2 is installed, `raw_backend_data.r2` contains:

**functions** - Array with function metadata (name, address, size, complexity)

**disassembly** - Assembly code for specific functions (main/entry)

See radare2 documentation for complete field descriptions.

## Complete Example

Full output example available in the main repository documentation.

## Programmatic Access

### Python

```python
import json, subprocess
result = subprocess.run(['caspoon', '/path'], capture_output=True, text=True)
report = json.loads(result.stdout)
print(report['arch'], report['protections']['pie'])
```

### JavaScript

```javascript
const { execSync } = require('child_process');
const output = execSync('caspoon /path').toString();
const report = JSON.parse(output);
```

## Filtering Examples

Use `jq` to filter results:

```bash
# No stack canary
caspoon /path | jq 'select(.protections.canary == false)'

# Strings containing "password"
caspoon /path | jq '.strings[] | select(contains("password"))'

# High complexity functions
caspoon /path | jq '.raw_backend_data.r2.functions[] | select(.cc > 10)'
```

## Schema

Output is stable but may be extended with new fields. Existing fields won't be removed or change types without major version bump.

## Next Steps

- **[Getting Started](Getting-Started)** - Programmatic usage examples
- **[Analysis Features](Analysis-Features)** - Field meanings
- **[Command Reference](Command-Reference)** - CLI options
