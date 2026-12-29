---
id: guide-development
title: "Development Guide"
status: normative
phase: phase-1
target_src: src/engine/
depends_on:
  - docs/02-architecture/module-contracts.md
  - docs/02-architecture/traceability-matrix.md
---

# Development Guide

## Principles for Contributors

- Follow the four design principles in [design-principles.md](../01-overview/design-principles.md).
- **SDD workflow:** Update contracts (`module-contracts.md`, `traceability-matrix.md`) and write an ADR (`07-decisions/`) *before* changing module boundaries in `src/engine/`.
- Never hardcode tickers, datasets, providers, or algorithm choices.

## Project Conventions (`src/engine/`)

- **Layout:** `src/engine/` package + `tests/` suite (mapped in [traceability-matrix.md](../02-architecture/traceability-matrix.md)).
- **Python & Packaging:** Python `>= 3.11`, managed via `uv` (`uv.lock`).
- **Config & Validation:** Pydantic models (`extra="forbid"`) + Pandera data schemas.
- **Quality & Testing:** `pytest` (offline synthetic fixtures only), `ruff` (lint/format), and `mypy` / `pyright` (strict typing).

## Testing Expectations

- [ ] Contract/invariant tests for every implementation (shape, `asset_ids` alignment, finite values, budget sum).
- [ ] Determinism test: identical inputs + `seed` $\implies$ identical outputs.
- [ ] Backtest no-look-ahead test (`test_no_lookahead.py`).
- [ ] Golden metric tests on small known fixtures.

## Dependency Policy

- **Core stack:** NumPy, Pandas, SciPy, statsmodels, scikit-learn, CVXPY, PyPortfolioOpt, Pandera, matplotlib, Pytest; Parquet + manifests for storage.
- **Optional heavy deps:** PyTorch, MLflow, DuckDB (never required for Phase 1 MVP).
- **Excluded:** FastAPI, React, Postgres, Prefect, Docker.
