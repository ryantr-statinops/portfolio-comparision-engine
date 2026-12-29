---
id: overview-design-principles
title: "Design Principles"
status: normative
phase: phase-1
target_src: src/engine/
---

# Design Principles

> [!IMPORTANT]
> These four principles are **non-negotiable**. Every module and implementation in `src/engine/` must satisfy them.

## 1. Modularity

Each component is an independent module with a single responsibility and a clear contract.

- A module owns its domain logic and exposes it only through its contract.
- Modules never reach into another module's private internals.
- Cross-cutting concerns (config loading, logging, tracking) live at orchestration boundaries (`src/engine/pipeline/`), not inside algorithm logic.

## 2. Interchangeability

Any implementation can be replaced without changing dependent components.

```python
# Dependent code relies on the contract Protocol, never a concrete class:
def build_mu(estimator: ReturnEstimatorProtocol, returns: ReturnPanel) -> ExpectedReturnResult:
    return estimator.estimate_returns(returns)
```

- Swap `historical_mean` for `xgboost` as Return Estimator.
- Swap `sample` for `ledoit_wolf` as Covariance Estimator.
- Swap `mean_variance` for `risk_parity` as Optimizer.

## 3. Input / Output Independence

Modules accept and emit standardized schemas (`src/engine/contracts/`).

> [!WARNING]
> **Hardcoding is strictly forbidden** for tickers/assets, dataset paths, data providers, forecasting models, or optimization algorithms inside core module logic.

Every module must be runnable in isolation given a valid contract input—enabling offline unit testing with synthetic fixtures.

## 4. Reproducibility

Every experiment must capture enough state to reproduce its exact result:

$$
\text{Resolved Config} + \text{Data Version} + \text{Code Version (Git SHA)} + \text{Seed} \implies \text{Deterministic Result}
$$

- Input dataset identity and `data_version`.
- Component names, versions, and full resolved configuration.
- Execution metadata (UTC timestamp, Python/package versions, `seed`).
- Output metrics and artifacts (weights, covariance matrices, plots, logs).

## Enforcement Checklist (PR / Code Review)

- [ ] Implements a documented `Protocol` and DTO from [module-contracts.md](../02-architecture/module-contracts.md).
- [ ] Zero hardcoded assets, datasets, providers, or algorithm names.
- [ ] All parameters explicit, schema-validated, and serialized into resolved config.
- [ ] Deterministic given `seed`, or explicitly documents non-determinism.
- [ ] Offline unit tests pass with synthetic fixtures (no network calls).
- [ ] Emits required metadata (`method`, `params`, `generated_at`).
