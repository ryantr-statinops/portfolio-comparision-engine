# Module 02 — Forecasting Engine

## Responsibility

Produce expected return estimates (`mu`) per asset over a configured horizon. This module is **optional** in the pipeline.

## Contract (summary)

- Interface: `estimate_returns(returns: ReturnPanel, config) -> ExpectedReturnResult`
- Input: `ReturnPanel`, `ReturnEstimatorConfig`.
- Output: `ExpectedReturnResult` (`mu`, horizon, confidence optional, metadata).
- Full contract: [`../02-architecture/module-contracts.md`](../02-architecture/module-contracts.md#2-forecasting-engine-contract-return-estimator).

## Planned implementations

| Name (registry key) | Description |
|---|---|
| `historical_mean` | Mean of historical returns over a window (baseline) |
| `arima` | ARIMA/auto-ARIMA per asset (statsmodels) |
| `xgboost` | Gradient-boosted tree regressor |
| `sklearn` | Configurable scikit-learn regressor (e.g., Ridge/ElasticNet) |
| `pytorch` | Neural model (e.g., MLP/LSTM) for return prediction |

## Configuration (example shape)

```yaml
return_estimator:
  name: historical_mean
  horizon: 21D
  params:
    window: 252
    annualize: true
```

## Capabilities

- Multi-horizon forecasting (1D, 1W, 1M, etc., as declared).
- Forecast uncertainty estimation when the model supports it (`confidence` field).
- Model comparison via identical input panel + experiment tracking.

## Edge cases / rules

- Must not leak future data (train window ends at decision time).
- Output universe must match requested universe; dropped assets must be explicit.
- NaN/inf outputs are invalid (fail or flag per contract).
- A "no-op"/historical estimator must exist so the pipeline can run without ML.
- Feature engineering (if any) is internal to the implementation but must be deterministic/config-recorded.

## Out of scope

- Covariance/risk estimation (Module 03).
- Portfolio weight construction (Module 04).
