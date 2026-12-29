---
id: mod-02-forecasting-engine
title: "Module 02 — Forecasting Engine"
status: normative
phase: phase-1
target_src: src/engine/forecasting/
target_tests: tests/forecasting/
depends_on:
  - docs/03-reference/module-contracts.md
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

## 4. Mathematical Specification

For `historical_mean` over lookback window $W$, annualization factor $P$, and horizon length $h$ (in periods):
$$
\hat{\mu}_i = \frac{1}{W} \sum_{k=t-W+1}^{t} r_{i,k}, \qquad \hat{\mu}_{i,\text{ann}} = \hat{\mu}_i \cdot P, \qquad \hat{\mu}_{i,h} = \hat{\mu}_i \cdot h
$$

- **Precedence:** If `params.annualize == True`, return $\hat{\mu}_{i,\text{ann}}$; otherwise scale to `horizon` ($\hat{\mu}_{i,h}$).

## 5. Invariants & Error Taxonomy

> [!IMPORTANT]
> **No Future Leakage:** Training window must end strictly at or before decision date $t$. Output `mu` must contain zero `NaN`/`inf` values.

| Exception | Trigger |
|---|---|
| `InsufficientHistoryError` | `len(returns) < window` |
| `ContractValidationError` | Invalid `horizon` format or `NaN` in output $\mu$ |

## 6. Configuration Schema

```yaml
return_estimator:
  name: historical_mean
  horizon: 21D            # top-level field per ReturnEstimatorConfig
  params:
    window: 252
    annualize: true
```

## 7. Acceptance & Verification Tests

- [ ] `test_historical_mean.py`: Matches analytical mean & annualization on synthetic `ReturnPanel`.
- [ ] `test_contracts.py`: Preserves `asset_ids` order, raises `InsufficientHistoryError` on short panels.
