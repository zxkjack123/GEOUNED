# GEOUNED

## Project Overview

GEOUNED is a conversion tool between CAD (Computer-Aided Design) and CSG (Constructive Solid Geometry) formats for Monte Carlo particle transport codes (OpenMC, Phits, Serpent, MCNP).

## Tech Stack

- **Language**: Python 3.8+ (developed on 3.12)
- **Build**: setuptools + setuptools_scm
- **Lint**: ruff
- **Format**: black (line-length = 128)
- **Test**: pytest
- **Source layout**: `src/` layout (`src/geouned/`)

## Project Structure

```
src/geouned/
  GEOUNED/          # CAD → CSG conversion (geouned_cadtocsg)
    conversion/     # Cell definition logic
    decompose/      # Geometry decomposition
    loadfile/       # STEP file loading
    write/          # Output formatters (OpenMC, MCNP, Serpent, Phits)
    cuboid/         # Cuboid translation
    void/           # Void region detection
    utils/          # Shared utilities
  GEOReverse/       # CSG → CAD conversion (geouned_csgtocad)
    Modules/        # Parsing, building, processing
      Parser/       # Input parsers
      Utils/        # Utility functions
    scripts/        # CLI entry points
tests/              # pytest test suite
```

## Commands

```bash
# Lint
ruff check src/ tests/

# Format
black src/ tests/

# Test
pytest

# Install (editable)
pip install -e .
```

## Conventions

- Do not add comments unless explicitly asked.
- Follow existing code style (black, line-length 128).
- Source code lives under `src/geouned/`, not the repo root.
- Two main subpackages: `GEOUNED` (CAD→CSG) and `GEOReverse` (CSG→CAD).
