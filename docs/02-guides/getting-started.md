---
id: guide-getting-started
title: "Getting Started"
status: draft
phase: phase-1
target_src: src/engine/cli/main.py
---

# Getting Started

> [!NOTE]
> PortfolioLab is currently in the **documentation/spec phase**. `src/engine/` will be scaffolded following [roadmap.md](../05-roadmap/roadmap.md).

## Prerequisites (Planned Phase 1 MVP)

- Python `>= 3.11`
- `uv` (recommended) or `pip`

## Planned Setup & First Run

```bash
cd portfolio-comparision-engine
uv sync
uv run pytest
uv run portfoliolab run --config configs/experiments/mvp_mvo.yaml
```

## What Phase 1 MVP Will Support

- Load and validate CSV/Parquet market data into canonical `PricePanel` / `ReturnPanel`.
- Optimize portfolios with `mean_variance`, `min_variance`, and `risk_parity`.
- Backtest with configurable rebalance frequency, `warm_up_window`, and transaction costs.
- Output `MetricsReport`, local run records, and `matplotlib` plots.
