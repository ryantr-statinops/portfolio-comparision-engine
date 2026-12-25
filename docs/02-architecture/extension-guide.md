# Extension Guide

How to add a new implementation without changing other modules.

## Core rule

Adding a new implementation means: **implement the contract + register it + test it**. No edits to other modules' logic.

## Adding a new Return Estimator (example)

1. **Read the contract**: `02-architecture/module-contracts.md` (Return Estimator) and `04-modules/02-forecasting-engine.md`.
2. **Implement the interface**:
   - Create a new implementation (e.g., `forecasting/estimators/xgboost.py`).
   - Accept `ReturnPanel` + `ReturnEstimatorConfig`; return `ExpectedReturnResult`.
   - Expose `name = "xgboost"` (stable registry key).
3. **Handle config/params**:
   - Declare supported params and defaults.
   - Validate params early; fail with a clear error.
4. **Register**:
   - Add to the forecasting estimator registry/factory (one-line registration).
5. **Test in isolation**:
   - Unit test with a synthetic `ReturnPanel` fixture (no network, no real vendor data).
   - Assert contract invariants: correct `asset_ids`, no NaN/inf, horizon respected, metadata present.
6. **Document**:
   - Add the implementation to the "Implementations" list in `04-modules/02-forecasting-engine.md` (name, params, notes).
7. **Wire via config** (no code change elsewhere):
   ```yaml
   return_estimator:
     name: xgboost
     params:
       horizon: 21D
       n_estimators: 200
   ```

## Same pattern for other module roles

| Role | Contract to implement | Registry |
|---|---|---|
| Return Estimator | `estimate_returns(...) -> ExpectedReturnResult` | forecasting registry |
| Volatility/Covariance Estimator | `estimate_covariance(...) -> CovarianceResult` | risk registry |
| Tail Risk Estimator | `estimate_tail_risk(...) -> TailRiskResult` | risk registry |
| Optimizer | `optimize(...) -> OptimizationResult` | optimization registry |
| Data Source | loader returning canonical panel + validation | data registry |
| Metric | `compute(returns/curve, config) -> value/series` | evaluation metric registry |

## Checklist for any new implementation

- [ ] Satisfies the role contract (inputs/outputs/invariants).
- [ ] No hardcoded assets, datasets, providers, or paths.
- [ ] Params declared with defaults; validated.
- [ ] Deterministic given seed, or records seed/non-determinism.
- [ ] Unit tests with synthetic fixtures (passes offline).
- [ ] Registered under a unique stable name.
- [ ] Documented in the module's doc file.
- [ ] Does not modify other modules' logic.

## When you must change a contract

If a new capability cannot fit the existing contract:
1. Write an ADR in `07-decisions/` (context, options, decision, consequences).
2. Version/extend the contract in `02-architecture/module-contracts.md` (prefer backward-compatible extension).
3. Update affected implementations and tests.
4. Never silently change a contract in code only.
