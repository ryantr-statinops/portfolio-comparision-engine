---
id: roadmap
title: "Roadmap"
status: normative
phase: phase-1
target_src: src/engine/
---

# Roadmap

Phased delivery plan for `src/engine/`. Each phase delivers testable capability while preserving normative contracts.

```mermaid
flowchart LR
    P1["Phase 1: MVP<br/>Data + MVO/MinVar/RP + Backtest"] --> P2["Phase 2: Quant Expansion<br/>Forecasting + Risk + HRP/BL/CVaR"]
    P2 --> P3["Phase 3: Engine Maturity<br/>MLflow + Plugins + Reporting"]
```

## Phase 1 — MVP (Runnable Research Loop)

Execution plan: [phase-1-mvp.md](phase-1-mvp.md)

**Goal:** End-to-end `src/engine/` pipeline on historical data with swappable optimizers.

- [ ] Data ingestion (CSV/Parquet) + Pandera validation + SHA-256 manifests ([01-data-management.md](../03-reference/modules/01-data-management.md)).
- [ ] Baseline estimators: `historical_mean` ([02-forecasting-engine.md](../03-reference/modules/02-forecasting-engine.md)); covariance (`sample`, `ledoit_wolf`) & historical tail risk ([03-risk-modeling-engine.md](../03-reference/modules/03-risk-modeling-engine.md)).
- [ ] Optimizers: `mean_variance`, `min_variance`, `risk_parity` ([04-portfolio-optimization-engine.md](../03-reference/modules/04-portfolio-optimization-engine.md)).
- [ ] Historical backtesting (rebalance, `warm_up_window`, turnover costs) + canonical metrics + basic `report.py` ([05-strategy-evaluation.md](../03-reference/modules/05-strategy-evaluation.md)).
- [ ] Local run records (`./runs/`) + basic `matplotlib` plots + CLI (`portfoliolab`). (`compare.py` full cross-run workflows in Phase 3.)

**Exit criteria:** Run two optimizer configs on the same dataset via library/CLI and compare metrics reproducibly.

## Phase 2 — Quant Research Expansion

Execution plan: [phase-2-quant-expansion.md](phase-2-quant-expansion.md)

- [ ] Forecasting Engine: `arima`, `xgboost`, `sklearn`, `pytorch` ([02-forecasting-engine.md](../03-reference/modules/02-forecasting-engine.md)).
- [ ] Risk Modeling: `ewma`, `garch`, `dcc_garch`, `lstm_vol` ([03-risk-modeling-engine.md](../03-reference/modules/03-risk-modeling-engine.md)).
- [ ] Optimizers: `hrp`, `black_litterman`, `cvar_optimization` + sector/turnover constraints.
- [ ] Optional embedded DuckDB analytics over Parquet + run tables.

**Exit criteria:** Swap return/risk estimators independently and compare their impact on the same optimizer.

## Phase 3 — Engine Maturity & Tracking

Execution plan: [phase-3-engine-maturity.md](phase-3-engine-maturity.md)

- [ ] MLflow integration (file store or SQLite backend) ([06-experiment-management.md](../03-reference/modules/06-experiment-management.md)).
- [ ] Side-by-side comparison workflows via CLI/notebook/Markdown reports.
- [ ] Plugin-based third-party registration and full `matplotlib` reporting suite.
