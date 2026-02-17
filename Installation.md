# Installation — platform commands

Install required tools and runtimes.

Debian / Ubuntu:

```
sudo apt update
sudo apt install -y git curl build-essential nodejs npm docker.io
```

macOS (Homebrew):

```
brew update
brew install git node docker
```

Windows (Chocolatey):

```
choco install -y git nodejs-lts docker-desktop
```

Language runtimes:
- Node: npm install
- Python: pip install -r requirements.txt
- Go: go mod download

Container build and run:

```
docker build -t spoons16:eval .
docker run --rm -it -p 8080:8080 spoons16:eval
```

Notes: Install dependency scanners and run them against the built artifacts during evaluation.
