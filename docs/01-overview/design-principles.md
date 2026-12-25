# Design Principles

These principles are non-negotiable. Every module and implementation must satisfy them.

## 1. Modularity

Each component is an independent module with a single responsibility and a clear interface.

- A module owns its logic and exposes it only through its contract.
- Modules do not reach into each other's internals.
- Cross-cutting concerns (logging, config loading, tracking) are handled at orchestration boundaries, not baked into algorithm logic.

## 2. Interchangeability

Any implementation can be replaced without changing dependent components.

Examples:
- Swap `HistoricalMean` for `XGBoost` as the Return Estimator.
- Swap `EWMA` for `GARCH` as the Volatility Estimator.
- Swap `SampleCovariance` for `LedoitWolf` as the Covariance Estimator.
- Swap `MeanVariance` for `RiskParity` as the Optimizer.

This requires: a shared contract per module role, a registry/factory for selection, and no implementation-specific assumptions downstream.

## 3. Input / Output Independence

Modules accept inputs and produce outputs conforming to standardized schemas.

Hardcoding is forbidden for:
- A specific ticker or asset.
- A specific dataset.
- A specific forecasting model.
- A specific optimization algorithm.
- A specific data provider.

A module must be runnable in isolation when given a valid input that satisfies its contract. This enables unit testing, benchmarking, and reuse outside the full pipeline.

## 4. Reproducibility

Every experiment must record enough information to reproduce its result:

- Input dataset identity and data version.
- Model/algorithm identity and version.
- Parameters and full resolved configuration.
- Execution metadata (run time, environment, random seed).
- Output metrics.
- Results and artifacts (weights, forecasts, covariance matrices, plots, logs as applicable).

"Same config + same data version => same result" is the target. Where non-determinism exists (e.g., neural models), the seed and runtime must be recorded.

## Enforcement checklist (for new code)

- [ ] Implements a documented contract from `02-architecture/module-contracts.md`.
- [ ] No hardcoded asset/dataset/provider/algorithm.
- [ ] Configurable via parameters; defaults are explicit.
- [ ] Deterministic given seed, or records non-determinism.
- [ ] Unit-testable with synthetic/fixture input (no external service required).
- [ ] Emits/returns metadata needed for experiment tracking.
