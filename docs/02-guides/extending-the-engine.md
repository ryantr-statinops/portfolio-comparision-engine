---
id: arch-extension-guide
title: "Extension Guide"
status: normative
phase: phase-1
target_src: src/engine/pipeline/registry.py
depends_on:
  - docs/03-reference/module-contracts.md
---

# Extension Guide

Adding a new implementation means: **implement the contract Protocol + register it + test it**. No edits to other modules' logic.

## Step-by-Step: Adding a Return Estimator

1. **Read the contract:** [`module-contracts.md#2-forecasting-engine-contract`](../03-reference/module-contracts.md#2-forecasting-engine-contract-srcenginecontractsestimatorspy) and [`02-forecasting-engine.md`](../03-reference/modules/02-forecasting-engine.md).
2. **Implement the `Protocol`:** Create `src/engine/forecasting/xgboost.py` implementing `ReturnEstimatorProtocol` (`name = "xgboost"`).
3. **Validate parameters early:** Raise `ContractValidationError` on invalid window/hyperparameters.
4. **Register in `src/engine/pipeline/registry.py`:**

```diff
  FORECASTING_REGISTRY = {
      "historical_mean": HistoricalMeanEstimator,
+     "xgboost": XGBoostReturnEstimator,
  }
```

5. **Write isolated unit tests:** Add `tests/forecasting/test_xgboost.py` using synthetic `ReturnPanel` fixtures (no network).
6. **Document & wire via YAML** (with `horizon` at top-level of `return_estimator`):

```yaml
return_estimator:
  name: xgboost
  horizon: 21D
  params:
    n_estimators: 200
```

## Registry Mapping

All registries live in `src/engine/pipeline/registry.py`:

| Role | Contract (`src/engine/contracts/`) | Registry Dict (`pipeline/registry.py`) |
|---|---|---|
| Data Source | `DataLoaderProtocol` | `DATA_LOADER_REGISTRY` |
| Return Estimator | `ReturnEstimatorProtocol` | `FORECASTING_REGISTRY` |
| Covariance Estimator | `CovarianceEstimatorProtocol` | `COVARIANCE_REGISTRY` |
| Tail Risk Estimator | `TailRiskEstimatorProtocol` | `TAIL_RISK_REGISTRY` |
| Optimizer | `OptimizerProtocol` | `OPTIMIZER_REGISTRY` |
| Metric | `MetricProtocol` | `METRIC_REGISTRY` |

## When a Contract Must Change

1. Write an ADR in `04-decisions/`.
2. Update `03-reference/module-contracts.md` and `03-reference/traceability-matrix.md`.
3. Update affected implementations and tests.
