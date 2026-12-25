# Module 03 — Risk Modeling Engine

## Responsibility

Estimate portfolio risk inputs: volatility, covariance/correlation, and tail risk (VaR/CVaR). This module is **optional** when an optimizer does not require its outputs.

## Contract (summary)

- Covariance: `estimate_covariance(returns: ReturnPanel, config) -> CovarianceResult`
- Tail risk: `estimate_tail_risk(returns, config) -> TailRiskResult`
- Full contract: [`../02-architecture/module-contracts.md`](../02-architecture/module-contracts.md#3-risk-modeling-engine-contract).

## Sub-components

| Component | Role |
|---|---|
| Volatility estimator | Per-asset (and optionally portfolio) volatility |
| Covariance estimator | N x N covariance matrix (primary optimizer input) |
| Correlation estimator | Derived or directly modeled correlation |
| Tail risk estimator | VaR / CVaR at confidence levels |

## Planned implementations

| Name (registry key) | Type | Description |
|---|---|---|
| `sample` | covariance | Sample covariance matrix |
| `ledoit_wolf` | covariance | Shrinkage covariance (Ledoit-Wolf) |
| `ewma` | volatility/cov | Exponentially weighted moving average |
| `garch` | volatility | GARCH-family volatility (per-asset) |
| `dcc_garch` | covariance | Dynamic conditional correlation |
| `lstm_vol` | volatility | LSTM-based volatility model |

## Configuration (example shape)

```yaml
covariance_estimator:
  name: ledoit_wolf
  params:
    window: 252
    annualize: true

tail_risk:
  name: historical
  params:
    confidence_levels: [0.95, 0.99]
```

## Edge cases / rules

- Covariance matrix must be symmetric and PSD; if an estimator produces non-PSD output, apply a documented correction (e.g., near-PSD projection) and record it in metadata.
- Asset order/labels must be explicit and consistent with `mu`/optimizer inputs.
- Annualization must be declared (factor + frequency).
- Look-ahead forbidden in rolling/backtest contexts.
- Missing/insufficient history: fail clearly (minimum window requirement per implementation).

## Out of scope

- Return forecasting (Module 02).
- Weight optimization (Module 04).
