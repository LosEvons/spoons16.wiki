# Output Format — JSON schema example 🧾

Primary fields (JSON):

```
{
  "path": "/bin/ls",
  "arch": "x86-64",
  "bits": 64,
  "file_type": "ELF",
  "stripped": false,
  "protections": {
    "pie": "full",
    "nx": true,
    "canary": true,
    "relro": "full"
  },
  "imports": ["printf", "malloc", "free"],
  "strings": ["Usage: ls [OPTION]..."],
  "details": {}
}
```

Field notes:
- path — analyzed file path
- arch / bits — architecture and bit-width
- protection flags — PIE, NX, canary, RELRO (string/boolean as shown)
- imports / strings — arrays of findings for quick filtering
- details — backend-specific data (may be nested)

Usage: prefer JSON for parsing (jq, scripts), or redirect output to a file for triage.
