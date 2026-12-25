# Getting Started

> PortfolioLab is in the documentation/scaffolding phase. This guide will be updated as the MVP is implemented.

## Planned (Phase 1 MVP)

### Prerequisites
- Python >= 3.11 (target; confirm in `pyproject.toml` when created)
- `uv` (recommended) or `pip`

### Setup (planned)

```bash
# clone / enter repo
cd portfolio-comparision-engine

# install
uv sync

# run tests
uv run pytest

# run an experiment (example)
uv run portfoliolab run --config configs/experiments/mvp_mvo.yaml
```

## What the MVP will support

- Load price data from CSV/Parquet.
- Validate and compute returns.
- Optimize with: Mean-Variance, Minimum Variance, Risk Parity.
- Backtest with configurable rebalance and transaction costs.
- Output performance metrics and basic comparison.

## Current status

- Docs/contracts: in progress (this folder).
- Code: not yet scaffolded.

See [`../08-roadmap/roadmap.md`](../08-roadmap/roadmap.md) for phased delivery.
