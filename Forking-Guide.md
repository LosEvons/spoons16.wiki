# Forking Guide

This guide helps you customize and extend Caspoon for your specific needs.

## Why Fork?

Common reasons to fork Caspoon:
- Add analysis for proprietary file formats
- Integrate additional backends (Ghidra, Binary Ninja)
- Customize output format
- Add domain-specific detection
- Create specialized UI views
- Build custom workflows

## Quick Start

### 1. Fork the Repository

```bash
# On GitHub, click "Fork" button
# Then clone your fork:
git clone https://github.com/YOUR_USERNAME/spoons16.git
cd spoons16/caspoon

# Add upstream remote
git remote add upstream https://github.com/LosEvons/spoons16.git
```

### 2. Install for Development

```bash
# Install with dev dependencies
pip install -e ".[dev]"

# Verify installation
caspoon --help
pytest -m "not slow"
```

### 3. Understand the Architecture

Caspoon follows a **pipeline-based modular design**:

```
Entry Point (CLI/TUI)
        ↓
  ReconRunner ← Orchestrates pipeline
        ↓
ExecutableReport ← Central data model
        ↓
  ┌─────┴─────┬─────────┬──────────┐
  ↓           ↓         ↓          ↓
Recon      Recon     Recon      Recon
Module 1   Module 2  Module 3   Module N
```

**Key concept:** Each recon module enriches the `ExecutableReport` object.

## Adding a New Analysis Module

### Example: Add Entropy Analysis

**1. Create the module** (`caspoon/recon/entropy.py`):

```python
"""Entropy analysis module for detecting packed/encrypted binaries."""

import math
from pathlib import Path
from collections import Counter
from ..core.models import ExecutableReport


class EntropyRecon:
    """Calculate file entropy to detect packing/encryption."""
    
    name = "entropy"
    
    def run(self, path: str, report: ExecutableReport) -> ExecutableReport:
        """
        Calculate Shannon entropy of the binary.
        
        Args:
            path: Path to binary
            report: Report to enrich
            
        Returns:
            Enriched report with entropy data
        """
        try:
            entropy = self._calculate_entropy(path)
            
            # Add to report (extend model if needed)
            if not hasattr(report, 'entropy'):
                report.entropy = {}
            
            report.entropy['overall'] = entropy
            report.entropy['is_packed'] = entropy > 7.0  # High entropy suggests packing
            
        except Exception as e:
            print(f"Entropy analysis failed: {e}")
        
        return report
    
    def _calculate_entropy(self, path: str) -> float:
        """Calculate Shannon entropy of file."""
        with open(path, 'rb') as f:
            data = f.read()
        
        if not data:
            return 0.0
        
        # Count byte frequencies
        counter = Counter(data)
        length = len(data)
        
        # Calculate entropy
        entropy = 0.0
        for count in counter.values():
            probability = count / length
            entropy -= probability * math.log2(probability)
        
        return entropy
```

**2. Update the data model** (`caspoon/core/models.py`):

```python
from dataclasses import dataclass, field

@dataclass
class ExecutableReport:
    """Executable analysis report."""
    path: str = ""
    arch: str = ""
    bits: int = 0
    file_type: str = ""
    stripped: bool = False
    protections: ProtectionInfo = field(default_factory=ProtectionInfo)
    strings: list[str] = field(default_factory=list)
    imports: list[str] = field(default_factory=list)
    exports: list[str] = field(default_factory=list)
    raw_backend_data: dict = field(default_factory=dict)
    
    # Add entropy field
    entropy: dict = field(default_factory=dict)
```

**3. Register the module** (`caspoon/core/runner.py`):

```python
from ..recon.entropy import EntropyRecon

class ReconRunner:
    def __init__(self):
        self.steps = [
            FileInfoRecon(),
            ProtectionsRecon(),
            StringsRecon(),
            ImportExportRecon(),
            EntropyRecon(),  # Add your module
            R2BackendRecon(),
        ]
```

**4. Add tests** (`caspoon/tests/unit/recon/test_entropy.py`):

```python
import pytest
from caspoon.recon.entropy import EntropyRecon
from caspoon.core.models import ExecutableReport


class TestEntropyRecon:
    def test_entropy_calculation(self, tmp_path):
        """Test entropy calculation on known data."""
        # Create test file with low entropy
        test_file = tmp_path / "low_entropy"
        test_file.write_bytes(b'\x00' * 1000)
        
        recon = EntropyRecon()
        report = ExecutableReport(path=str(test_file))
        result = recon.run(str(test_file), report)
        
        assert 'overall' in result.entropy
        assert result.entropy['overall'] < 1.0  # Low entropy
        assert result.entropy['is_packed'] is False
    
    def test_high_entropy_detection(self, tmp_path):
        """Test detection of high entropy (packed) files."""
        import os
        
        # Create file with random data (high entropy)
        test_file = tmp_path / "high_entropy"
        test_file.write_bytes(os.urandom(1000))
        
        recon = EntropyRecon()
        report = ExecutableReport(path=str(test_file))
        result = recon.run(str(test_file), report)
        
        assert result.entropy['overall'] > 7.0
        assert result.entropy['is_packed'] is True
```

**5. Run tests:**

```bash
pytest tests/unit/recon/test_entropy.py -v
pytest -m "not slow" --cov=caspoon
```

## Adding a New Backend

### Example: Ghidra Backend

**1. Create backend** (`caspoon/backends/ghidra_backend.py`):

```python
"""Ghidra backend for advanced decompilation."""

import subprocess
import json
from pathlib import Path


class GhidraBackend:
    """Interface to Ghidra headless analyzer."""
    
    def __init__(self, ghidra_path: str = "/opt/ghidra"):
        self.ghidra_path = Path(ghidra_path)
        self.analyzer = self.ghidra_path / "support" / "analyzeHeadless"
    
    def is_available(self) -> bool:
        """Check if Ghidra is installed."""
        return self.analyzer.exists()
    
    def analyze(self, binary_path: str) -> dict:
        """
        Run Ghidra analysis and return results.
        
        Args:
            binary_path: Path to binary
            
        Returns:
            Analysis results as dict
        """
        if not self.is_available():
            raise RuntimeError("Ghidra not found")
        
        # Create Ghidra script to export analysis
        script = self._create_export_script()
        
        # Run headless analysis
        result = subprocess.run([
            str(self.analyzer),
            "/tmp",  # Project directory
            "temp_project",
            "-import", binary_path,
            "-scriptPath", str(script.parent),
            "-postScript", script.name,
            "-deleteProject"
        ], capture_output=True, text=True, timeout=60)
        
        # Parse output
        return self._parse_results(result.stdout)
    
    def _create_export_script(self) -> Path:
        """Create Ghidra script to export analysis as JSON."""
        # Implementation details...
        pass
    
    def _parse_results(self, output: str) -> dict:
        """Parse Ghidra output."""
        # Implementation details...
        pass
```

**2. Create recon wrapper** (`caspoon/backends/ghidra_recon.py`):

```python
"""Ghidra recon module."""

from ..core.models import ExecutableReport
from .ghidra_backend import GhidraBackend


class GhidraRecon:
    """Recon module using Ghidra backend."""
    
    name = "ghidra"
    
    def __init__(self):
        self.backend = GhidraBackend()
    
    def run(self, path: str, report: ExecutableReport) -> ExecutableReport:
        """Run Ghidra analysis."""
        if not self.backend.is_available():
            print("Ghidra not available, skipping")
            return report
        
        try:
            results = self.backend.analyze(path)
            report.raw_backend_data['ghidra'] = results
        except Exception as e:
            print(f"Ghidra analysis failed: {e}")
        
        return report
```

**3. Register and use:**

```python
# In runner.py
from ..backends.ghidra_recon import GhidraRecon

class ReconRunner:
    def __init__(self, use_ghidra=False):
        self.steps = [
            # ... existing modules
        ]
        
        if use_ghidra:
            self.steps.append(GhidraRecon())
```

## Customizing Output Format

### Add Custom Export Format

**Create exporter** (`caspoon/exporters/html_exporter.py`):

```python
"""HTML report exporter."""

from jinja2 import Template
from ..core.models import ExecutableReport


HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Analysis Report: {{ report.path }}</title>
    <style>
        /* CSS styles */
    </style>
</head>
<body>
    <h1>{{ report.path }}</h1>
    <section>
        <h2>Overview</h2>
        <p>Architecture: {{ report.arch }}</p>
        <p>Bits: {{ report.bits }}</p>
    </section>
    <section>
        <h2>Protections</h2>
        <ul>
            <li>PIE: {{ report.protections.pie }}</li>
            <li>NX: {{ report.protections.nx }}</li>
        </ul>
    </section>
</body>
</html>
"""


class HTMLExporter:
    """Export report as HTML."""
    
    def export(self, report: ExecutableReport, output_path: str):
        """Generate HTML report."""
        template = Template(HTML_TEMPLATE)
        html = template.render(report=report)
        
        with open(output_path, 'w') as f:
            f.write(html)
```

**Use it:**

```python
from caspoon.core.runner import ReconRunner
from caspoon.exporters.html_exporter import HTMLExporter

runner = ReconRunner()
report = runner.run("/bin/ls")

exporter = HTMLExporter()
exporter.export(report, "ls_report.html")
```

## Adding UI Views

### Custom TUI Tab

**Create view** (`caspoon/ui/views/entropy_view.py`):

```python
"""Entropy visualization view."""

from textual.widgets import Static
from textual.containers import VerticalScroll


class EntropyView(VerticalScroll):
    """Display entropy analysis results."""
    
    def update_data(self, report):
        """Update view with report data."""
        self.remove_children()
        
        if not hasattr(report, 'entropy'):
            self.mount(Static("No entropy data available"))
            return
        
        entropy = report.entropy.get('overall', 0)
        is_packed = report.entropy.get('is_packed', False)
        
        # Create visualization
        bar = "█" * int(entropy * 10)
        status = "PACKED" if is_packed else "NORMAL"
        
        content = f"""
Entropy Analysis
================

Overall Entropy: {entropy:.2f} / 8.0
{bar}

Status: {status}

Interpretation:
  < 5.0  - Low entropy (normal uncompressed)
  5.0-7.0 - Medium (compressed or mixed)
  > 7.0  - High (packed, encrypted, or random)
        """
        
        self.mount(Static(content))
```

**Add to UI** (`caspoon/ui/app.py`):

```python
from .views.entropy_view import EntropyView

# In compose() method:
with TabPane("Entropy", id="entropy-tab"):
    yield EntropyView(id="entropy_view")

# In display_report() method:
self.query_one("#entropy_view", EntropyView).update_data(report)
```

## Best Practices

### Code Style

Follow existing conventions:
```bash
# Format with black
black caspoon/ tests/

# Lint with ruff
ruff check caspoon/ tests/

# Type check with mypy
mypy caspoon/
```

### Error Handling

Recon modules should handle errors gracefully:

```python
class MyRecon:
    def run(self, path: str, report: ExecutableReport) -> ExecutableReport:
        try:
            # Analysis logic
            result = self._analyze(path)
            report.my_field = result
        except FileNotFoundError:
            # Specific error handling
            print(f"File not found: {path}")
        except Exception as e:
            # General fallback
            print(f"Analysis failed: {e}")
        
        # Always return report
        return report
```

### Testing

Write comprehensive tests:

```python
@pytest.mark.unit
def test_basic_functionality():
    """Test normal operation."""
    pass

@pytest.mark.integration
def test_with_real_binary():
    """Test with actual binary."""
    pass

@pytest.mark.requires_mytool
def test_with_external_tool():
    """Test requiring external tool."""
    pass
```

Run tests:
```bash
pytest tests/unit/mymodule/
pytest -m "not slow" --cov=caspoon
```

### Documentation

Document your additions:

**Module docstring:**
```python
"""Entropy analysis module.

This module calculates Shannon entropy to detect:
- Packed executables (high entropy)
- Encrypted sections
- Compressed data

Usage:
    recon = EntropyRecon()
    report = recon.run("/path/to/binary", report)
"""
```

**Function docstrings:**
```python
def calculate_entropy(data: bytes) -> float:
    """
    Calculate Shannon entropy of byte data.
    
    Args:
        data: Binary data to analyze
        
    Returns:
        Entropy value between 0.0 and 8.0
        
    Raises:
        ValueError: If data is empty
    """
```

## Keeping Your Fork Updated

### Sync with Upstream

```bash
# Fetch upstream changes
git fetch upstream

# Merge into your main branch
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

### Resolve Conflicts

```bash
# If conflicts occur
git merge upstream/main
# Fix conflicts in files
git add .
git commit -m "Merge upstream changes"
git push origin main
```

### Rebase Your Feature Branch

```bash
git checkout my-feature
git rebase main
# Resolve conflicts if any
git push --force origin my-feature
```

## Contributing Back

Consider upstreaming useful features:

1. **Fork and create feature branch**
2. **Implement feature with tests**
3. **Follow code style** (black, ruff, mypy)
4. **Write documentation**
5. **Submit pull request** to upstream

See repository CONTRIBUTING guidelines for details.

## Example Custom Workflows

### Automated Malware Analysis

```python
# custom_malware_scan.py
from caspoon.core.runner import ReconRunner
from caspoon.recon.entropy import EntropyRecon  # Custom module
import sys

def is_suspicious(report):
    """Check if binary looks suspicious."""
    checks = []
    
    # High entropy suggests packing
    if report.entropy.get('is_packed'):
        checks.append("Packed/encrypted")
    
    # No protections is unusual
    if report.protections.pie == 'none':
        checks.append("No PIE")
    
    # Suspicious imports
    dangerous = ['system', 'exec', 'socket', 'fork']
    if any(imp in dangerous for imp in report.imports):
        checks.append("Dangerous imports")
    
    return checks

def main():
    runner = ReconRunner()
    report = runner.run(sys.argv[1])
    
    suspicious = is_suspicious(report)
    if suspicious:
        print(f"⚠️  SUSPICIOUS: {', '.join(suspicious)}")
        sys.exit(1)
    else:
        print("✓ Looks clean")
        sys.exit(0)

if __name__ == '__main__':
    main()
```

### Batch Security Audit

```python
# audit_directory.py
from pathlib import Path
from caspoon.core.runner import ReconRunner
import csv

def audit_directory(path):
    """Audit all binaries in directory."""
    runner = ReconRunner()
    results = []
    
    for binary in Path(path).rglob('*'):
        if not binary.is_file():
            continue
        
        try:
            report = runner.run(str(binary))
            results.append({
                'file': str(binary),
                'pie': report.protections.pie,
                'nx': report.protections.nx,
                'canary': report.protections.canary,
                'relro': report.protections.relro,
                'score': calculate_hardening_score(report)
            })
        except:
            pass
    
    return results

def calculate_hardening_score(report):
    """Calculate security score 0-100."""
    score = 0
    if report.protections.pie == 'full': score += 30
    if report.protections.nx: score += 25
    if report.protections.canary: score += 25
    if report.protections.relro == 'full': score += 20
    return score

# Save results
results = audit_directory('/usr/bin')
with open('audit.csv', 'w', newline='') as f:
    writer = csv.DictWriter(f, fieldnames=['file', 'pie', 'nx', 'canary', 'relro', 'score'])
    writer.writeheader()
    writer.writerows(results)
```

## Next Steps

- **[Getting Started](Getting-Started)** - Basic usage
- **[Installation](Installation)** - Setup development environment
- **[Troubleshooting](Troubleshooting)** - Common issues
- **GitHub Copilot Instructions** - Development guidelines in `.github/copilot-instructions.md`
