External Tools
==============

What: External integrations and short examples to run scanners and CI locally.

How to use:
- GitHub Actions: view .github/workflows/* and run locally with act or run the included scripts.
- Dependency scanners: npm audit, snyk test, pip-audit, or OSV queries.
- Static analysis: gosec, bandit, ESLint, clang-tidy as appropriate for language.
- Fuzzing: run available fuzz harnesses in tests/fuzz or use libFuzzer/AFL against instrumented builds.

Disclosure: For security issues, open an issue labelled "security" or follow the repository's disclosure process if present.
