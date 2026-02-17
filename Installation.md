Installation
============

What: Platform and dependency installation commands.

How to use:
- Linux (Debian/Ubuntu): sudo apt update && sudo apt install -y <packages>
- macOS (Homebrew): brew install <packages>
- Windows (Chocolatey): choco install <packages>

Container build:
- docker build -t tool-eval .
- docker run --rm -it tool-eval

Notes: Ensure dev tools (git, Docker, language runtimes) and dependency scanners are installed for evaluation.
