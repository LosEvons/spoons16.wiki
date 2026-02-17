Output Format
=============

What: Description of CLI output formats and fields.

How to use:
- JSON (recommended for parsing): includes fields such as id, status, message, timestamp, details.
Example:
{ "id": "req-1234", "status": "ok", "message": "done", "timestamp": "2026-02-17T11:00:00Z", "details": {} }

- Plain text: key: value lines suitable for quick inspection.

Tip: Use --json or equivalent flag to produce machine-readable output when available.
