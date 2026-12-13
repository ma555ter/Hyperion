[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25090391.svg)](https://doi.org/10.5281/zenodo.25090391) [![Concept DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25090390.svg)](https://doi.org/10.5281/zenodo.25090390)

# Hyperion — M₅₀₄ Streaming CLI & SDK Gateway

**Level:** L5 (SIRIUS Triad: Babylon ⊗ Centurion → **Hyperion**)  
**Parent Architecture:** [Continuum](https://github.com) (`10.5281/zenodo.25025373`)

## Overview
**Hyperion** (`gaudi-hyperion`) is the unified CLI and Python SDK gateway for sealing, inspecting, and unpacking payloads across the 504-cell Fano-Octonion manifold $M_{504}$ with Centurion (`0x16`) SUSY parity verification.

## Quick Start
```bash
# Seal a message along Fano orbit (step 7) at phase 21
python3 src/hyperion/cli.py seal "Secret Scroll of Thoth" --phase 21 --step 7 --secret "YOUR_KEY"

# Inspect phase telemetry & SUSY parity without revealing payload
python3 src/hyperion/cli.py inspect --phase 21
```

## Package Structure
- `src/hyperion/cli.py` — Core CLI/SDK implementation migrated from `Continuum`
- `pyproject.toml` — PEP 621 package metadata (`gaudi-hyperion`)
- `tests/test_hyperion_cli.py` — Automated CLI smoke verification
