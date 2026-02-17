# Output Format — machine and human

Short reference for parsing CLI output.

Formats:
- JSON (recommended): use --json when available.
- Plain text: 'key: value' lines for quick reading.

Common JSON fields (example):

```
{
  "id": "req-1234",
  "timestamp": "2026-02-17T11:00:00Z",
  "level": "info",
  "message": "operation complete",
  "details": {}
}
```

How to use: prefer --json for automation; map fields to your parsers (id, timestamp, level, message, details).
