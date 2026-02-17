# Analysis & Features — index and audit checklist

Where to look: source folders (e.g., src/, cmd/, pkg/), tests/, scripts/, and .github/workflows/.

Feature index (what and how to inspect):
- API endpoints — located in src/server or routes; run the service and exercise endpoints.
- CLI surface — located in bin/ or cmd/; use --help and run commands.
- Authentication & secrets handling — located in src/auth or config; review env var handling and token stores.
- Persistence and file I/O — located in db/, migrations/, or persistence modules; review for unsafe paths.
- Third-party integrations — integrations/ or adapters/; inspect outbound requests and retry logic.

Audit checklist (quick actions):
- Dependency audit: npm audit, snyk test, pip-audit, or equivalent.
- Static analysis: ESLint, go vet, gosec, bandit.
- Secrets scan: git-secrets, truffleHog, or rg/rg-like searches for common keys.
- Container scan: trivy image <image>
- Fuzzing: run available fuzz harnesses or use libFuzzer/AFL against instrumented builds.
- CI review: inspect .github/workflows for secrets exposure and test coverage.
- Logging: verify redaction and rotation policy in configuration.

Use this page as an index to the relevant source locations and quick commands for each check.
