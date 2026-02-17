# Getting Started — Minimal setup for evaluation

Purpose: Minimal reproducible steps to spin up the project for quick security evaluation.

Quick steps:
1. Clone repository:

```
git clone <repo-url>
cd <repo-dir>
```

2. Install dependencies (see Installation.md for platform details):

```
# Node
npm install
# Python
pip install -r requirements.txt
# Go
go mod download
```

3. Build and run:

```
npm run build
npm start
# or: ./bin/<tool> --help
```

4. Tests and evaluation:

```
npm test
# Run key CLI flows and exercise API endpoints; capture logs and network traffic.
```

Notes: Run inside a container or VM for isolation and artifact capture.
