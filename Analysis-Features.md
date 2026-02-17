Analysis & Features
===================

What: Short index of features and where to inspect code for security review.

How to use:
- Feature list: see source folders (e.g., src/, cmd/, pkg/) for implementations.
- Audit hooks: tests/, scripts/, and CI workflows expose test and analysis steps.
- Attack surface: network endpoints, command-line flags, file I/O, and third-party integrations.

Quick checks:
- Run dependency audits (see Command-Reference.md)
- Run static analysis and linters (see Command-Reference.md)
- Inspect CI/CD workflows under .github/workflows
