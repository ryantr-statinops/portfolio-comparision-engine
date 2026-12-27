---
id: mod-02-forecasting-engine
title: "Module 02 — Forecasting Engine"
status: normative
phase: phase-1
target_src: src/engine/forecasting/
target_tests: tests/forecasting/
depends_on:
  - docs/02-architecture/module-contracts.md
---

# Module 02 — Forecasting Engine

> [!NOTE]
> **Role:** Produce expected return estimates ($\mu$) per asset over a declared horizon. Optional stage.  
> **Target Package:** `src/engine/forecasting/` | **Test Suite:** `tests/forecasting/`

## 1. Scope & Boundaries

- **Owns:** Expected return estimators (`historical_mean` in Phase 1; `arima`, `xgboost`, `sklearn`, `pytorch` in Phase 2).
- **Does NOT own:** Covariance/risk estimation, portfolio weight optimization, backtest loop.

## 2. Target Package Layout (`src/engine/forecasting/`)

```text
src/engine/forecasting/
├── __init__.py
├── base.py              # BaseReturnEstimator & universe/NaN guards
├── registry.py          # Name-to-estimator registry
├── historical_mean.py   # Phase 1 baseline estimator
└── ml/                  # Phase 2+ (arima, sklearn, xgboost, pytorch)
```

## 3. Public API & Contracts

```python
class ReturnEstimatorProtocol(Protocol):
    name: str
    def estimate_returns(
        self, returns: ReturnPanel, config: ReturnEstimatorConfig
    ) -> ExpectedReturnResult: ...
```

| Registry Key | Phase | Description |
|---|---|---|
| `historical_mean` | Phase 1 | Rolling/expanding mean return baseline |
| `arima` | Phase 2 | Per-asset ARIMA (`statsmodels`) |
| `sklearn` / `xgboost` | Phase 2 | Tabular ML regressors |
| `pytorch` | Phase 2 | Neural sequence models (MLP/LSTM) |
