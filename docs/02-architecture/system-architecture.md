# System Architecture

## Overview

PortfolioLab is organized as a linear-but-configurable pipeline of independent modules. Each module has a stable contract (see [`module-contracts.md`](module-contracts.md)); concrete implementations are selected by configuration/registry.

The runtime is an embedded Python engine (library + CLI, notebook-friendly): the runner/orchestrator wires modules in-process and returns DataFrame/report artifacts (no web service).

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Orchestration / Runner                          │
│                 (loads config, resolves implementations, wires I/O)          │
└───────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────────┘
        │          │          │          │          │          │
        ▼          ▼          ▼          ▼          ▼          ▼
  ┌──────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────────┐
  │ 01 Data  │→│02 Fcst │→│03 Risk │→│04 Opt  │→│05 Eval │→│06 Experiment│
  │ Mgmt     │ │ Engine │ │ Model  │ │ Engine │ │        │ │ Mgmt       │
  └──────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └────────────┘
       │            │          │          │          │            │
       ▼            ▼          ▼          ▼          ▼            ▼
    prices/      mu (exp.   Sigma/vol/  weights   metrics     run record
    returns       returns)   risk         + meta   + report    + artifacts
```

## Module boundaries

| Module | Responsibility | Owns | Does NOT own |
|---|---|---|---|
| 01 Data Management | Ingest, validate, preprocess, serve market data | raw/processed storage, data validation | forecasting, risk math, optimization |
| 02 Forecasting Engine | Estimate expected returns (mu) | return-estimation models | covariance/risk, weights, backtest |
| 03 Risk Modeling Engine | Estimate volatility/covariance/risk (Sigma, VaR/CVaR) | risk models | return forecasting, weights, backtest |
| 04 Portfolio Optimization Engine | Compute portfolio weights | optimization algorithms & constraints | data fetching, forecasting, backtesting loop |
| 05 Strategy Evaluation | Backtest and compute performance/risk metrics | simulation loop, metric calculations | model training, optimization logic |
| 06 Experiment Management | Track, compare, reproduce experiments | run metadata, params, metrics, artifacts | domain math (delegates to 01-05) |

## Dependency rules

1. **Downward-only data flow.** A module consumes outputs of upstream modules via contracts; it never imports upstream internals.
2. **No lateral coupling.** Module 02 (forecasting) and Module 03 (risk) do not depend on each other; both feed Module 04.
3. **Optimizer is core and input-agnostic.** Module 04 accepts `mu` and/or `Sigma` (and constraints) regardless of how they were produced (historical, ML, manual).
4. **Orchestrator wires, modules compute.** Only the runner/pipeline layer knows which concrete implementations are selected. Modules receive plain data + config.
5. **Contracts over concrete types.** Depend on schema/abstract interface, not on `XGBoostEstimator` or `GARCHModel`.
6. **Optional stages.** Forecasting and/or risk modeling can be bypassed; the optimizer can run on historical estimates (see `data-flow.md`).

## Suggested runtime layers (implementation-time)

```
src/portfolio_lab/
  contracts/        # schemas / protocols (dataclasses, pydantic/pandera models)
  data/             # module 01
  forecasting/      # module 02
  risk/             # module 03
  optimization/     # module 04
  evaluation/       # module 05
  experiments/      # module 06
  pipeline/         # orchestration / runner / registry
  config/           # config loading & validation
  cli/              # CLI entrypoint (optional)
```

> This is a target layout for the codebase; it may be introduced incrementally by phase. The contract boundaries above apply regardless of layout. Storage and tracking are local (Parquet/manifest + optional embedded DuckDB/MLflow), not separate services.

## Extensibility mechanism (registry)

- Each module role defines a **base interface** (contract).
- Implementations register under a stable name (e.g., `return_estimator: historical_mean`).
- Configuration selects implementations by name + params.
- Adding a new implementation = new class/module + registry entry + tests; no edits to other module logic.
