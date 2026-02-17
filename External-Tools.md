# External Tools — scanners, CI, and disclosure

Short examples of external tools and how to run them.

CI and local runners:
- Inspect workflows: .github/workflows/*
- Run locally: act -P ubuntu-latest=nektos/act-environments-ubuntu:18.04 -j <job>

Dependency and vulnerability scanners:
- npm audit
- snyk test
- pip-audit -r requirements.txt

Static analysis and security linters:
- ESLint: npm run lint
- gosec: gosec ./...
- bandit: bandit -r .

Container scanning and hardening:
- trivy image <image>

Secret scanning and git hygiene:
- git-secrets --scan
- truffleHog <repo>

Fuzzing and dynamic testing:
- Run fuzz harnesses under tests/fuzz or use AFL/libFuzzer as applicable.

Disclosure: open an issue labelled "security" or follow SECURITY.md / maintainers' contact details in the repository.
