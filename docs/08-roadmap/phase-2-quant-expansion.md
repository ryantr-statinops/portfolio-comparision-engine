---
id: phase-2-plan
title: "Phase 2 — Quant Expansion Execution Plan"
status: draft
phase: phase-2
target_src: src/engine/
---

# Phase 2 — Quant Research Expansion: Execution Plan

**Goal:** swap return estimators and risk estimators independently and measure the impact on the same optimizer.
**Prereq:** Phase 1 exit criteria met.

## Milestones

| # | Milestone | Deliverables | Done when |
|---|---|---|---|
| 2.0 | Estimator interfaces | `ReturnForecaster` / `RiskModel` protocols; backtest takes them via config (default = Phase 1 sample estimates) | Phase 1 results unchanged (regression test) |
| 2.1 | Risk models (`engine/risk/`) | `ewma` first, then `garch`, `dcc_garch`, `lstm_vol` | PSD covariance output; fits only on past data; spec §8 tests |
| 2.2 | Forecasting (`engine/forecasting/`) | `arima`, `sklearn`, `xgboost`, `pytorch` | Walk-forward only, no leakage test; seeded determinism |
| 2.3 | New optimizers | `hrp`, `black_litterman`, `cvar_optimization` | Known-solution tests; BL reduces to prior with no views |
| 2.4 | Constraints | sector caps, turnover limits across optimizers | Infeasible → typed error; caps respected |
| 2.5 | Swap experiment | Config example: same optimizer, different estimators; comparison via `compare` | Exit-criteria test passes |
| 2.6 | DuckDB (optional) | Query Parquet + run tables | Can be cut without affecting exit criteria |
| 2.7 | Docs sync | Roadmap, traceability, experiments docs | Links valid |

```mermaid
flowchart LR
A[2.0 Interfaces]-->B[2.1 Risk]
A-->C[2.2 Forecasting]
A-->D[2.3 Optimizers]-->E[2.4 Constraints]
B-->F[2.5 Swap experiment]
C-->F
E-->F-->G[2.6 DuckDB]-->H[2.7 Docs]
```
2.1, 2.2, 2.3 run in parallel.

## Risks
- Heavy deps (torch, xgboost, arch): make them optional extras (`pip install .[ml]`), skip tests if missing.
- Slow fits: cache per-rebalance fits; keep CI on tiny data.
- Suggest ordering inside milestones by value: ewma → arima/sklearn → hrp → CVaR → GARCH/DCC → xgboost/pytorch/lstm.
