# Development Guide

## Principles for contributors

- Follow the four design principles: modularity, interchangeability, input/output independence, reproducibility.
- Contracts first: read/update `02-architecture/module-contracts.md` before changing module boundaries.
- No hardcoded tickers, datasets, providers, or algorithm choices in core logic.

## Adding a new implementation

See [`../02-architecture/extension-guide.md`](../02-architecture/extension-guide.md). Summary: implement contract -> register -> test with synthetic fixtures -> document.

## Project conventions (target)

- **Layout:** `src/` package (see `02-architecture/system-architecture.md` suggested layout).
- **Config:** typed config models (pydantic) validated at load time.
- **Data:** Pandas/NumPy for computation; Parquet + manifests for persisted panels (DuckDB optional for embedded analytics).
- **Testing:** `pytest`; unit tests per implementation using synthetic fixtures; no network in unit tests.
- **Quality:** `ruff` for lint/format, `mypy`/`pyright` for typing (to be confirmed in `pyproject.toml`).

## Testing expectations

- Contract/invariant tests for every implementation (shape, labels, NaN/inf, bounds, budget sum).
- Determinism test: same input + seed => same output.
- Backtest no-look-ahead test (decision uses only past data).
- Metric golden tests on small known fixtures.

## When changing behavior

- Bug fix: add a regression test.
- New implementation: add isolated unit tests + registry entry + doc update.
- Contract change: write an ADR (`07-decisions/`), update contract doc, update tests/implementations.

## Dependency policy

- Core engine stack: NumPy, Pandas, SciPy, statsmodels, scikit-learn, CVXPY, PyPortfolioOpt, Pandera, matplotlib, Pytest; Parquet for data artifacts.
- Keep heavy/optional deps (PyTorch, MLflow, DuckDB) optional where practical; no FastAPI/React/Postgres/Prefect/Docker in core scope.
- Pin/lock dependencies for reproducibility (uv lock).

## Security / hygiene

- Never commit secrets, API keys, or large raw datasets.
- Add `.env`, data/raw caches, and run artifacts to `.gitignore` as appropriate.
- Record data provenance; do not embed vendor data in source.
