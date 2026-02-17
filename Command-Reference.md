# Command Reference — CLI quick commands

One-line usage for common developer and evaluation tasks.

Core commands:

```
# Start local service
npm start

# Build artifacts
npm run build

# Run tests
npm test

# Static linting
npm run lint

# Dependency audit
npm run audit

# Binary/help
./bin/spoons16 --help

# Scan (example)
./bin/spoons16 scan --target <target> --json
```

Common flags:
- --json   — produce machine-readable output
- --config <file> — specify config file
- --verbose / --quiet — control verbosity

CI: inspect .github/workflows for automated commands used in the pipeline.
