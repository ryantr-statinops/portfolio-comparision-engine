---
id: traceability-matrix
title: "Traceability Matrix (Specs ↔ Contracts ↔ src/engine ↔ tests)"
status: normative
phase: phase-1
target_src: src/engine/
depends_on:
  - docs/02-architecture/module-contracts.md
---

# Traceability Matrix

This matrix maintains a 1-to-1 link between normative documentation, Python interfaces in `src/engine/`, and automated verification suites in `tests/`.

> [!IMPORTANT]
> Any change to a contract or module spec must update the corresponding row here and in `tests/` to prevent spec drift.

---

## 1. Core Contracts & Cross-Cutting Layers

| Spec Document | Contract / Section | Target Module (`src/engine/`) | Target Tests (`tests/`) |
|---|---|---|---|
| [module-contracts.md](module-contracts.md) | `PricePanel`, `ReturnPanel`, `ValidationReport` | `src/engine/contracts/data.py` | `tests/contracts/test_data_contracts.py` |
| [module-contracts.md](module-contracts.md) | `ExpectedReturnResult`, `CovarianceResult`, `TailRiskResult` | `src/engine/contracts/estimators.py` | `tests/contracts/test_estimator_contracts.py` |
| [module-contracts.md](module-contracts.md) | `OptimizationInput`, `OptimizationConstraints`, `OptimizationResult` | `src/engine/contracts/optimization.py` | `tests/contracts/test_optimization_contracts.py` |
| [module-contracts.md](module-contracts.md) | `StrategySpec`, `BacktestConfig`, `EvaluationResult` | `src/engine/contracts/evaluation.py` | `tests/contracts/test_evaluation_contracts.py` |
| [module-contracts.md](module-contracts.md) | `ExperimentRun`, `RunRecord`, `ComparisonReport` | `src/engine/contracts/experiments.py` | `tests/contracts/test_experiment_contracts.py` |
| [module-contracts.md](module-contracts.md) | Error Taxonomy (`EngineError` hierarchy) | `src/engine/contracts/errors.py` | `tests/contracts/test_errors.py` |
| [experiment-spec.md](../05-experiments/experiment-spec.md) | Config schema & resolved config builder | `src/engine/config/schema.py`, `resolver.py` | `tests/config/test_experiment_spec.py` |
| [system-architecture.md](system-architecture.md) | Pipeline orchestrator & registry | `src/engine/pipeline/runner.py`, `registry.py` | `tests/pipeline/test_runner.py` |
| [getting-started.md](../06-guides/getting-started.md) | CLI entrypoint (`portfoliolab`) | `src/engine/cli/main.py` | `tests/cli/test_cli.py` |

---

## 2. Domain Modules (01–06)

| Module Spec | Phase | Target Package (`src/engine/`) | Target Tests (`tests/`) |
|---|---|---|---|
| [01-data-management.md](../04-modules/01-data-management.md) | Phase 1 | `src/engine/data/{loaders,validator,preprocessor,returns,store}.py` | `tests/data/test_{loaders,validator,returns,store}.py` |
| [02-forecasting-engine.md](../04-modules/02-forecasting-engine.md) | Phase 1–2 | `src/engine/forecasting/{base,registry,historical_mean,...}.py` | `tests/forecasting/test_{historical_mean,contracts}.py` |
| [03-risk-modeling-engine.md](../04-modules/03-risk-modeling-engine.md) | Phase 1–2 | `src/engine/risk/{base,registry,sample,ledoit_wolf,ewma,tail}.py` | `tests/risk/test_{covariance,tail,psd}.py` |
| [04-portfolio-optimization-engine.md](../04-modules/04-portfolio-optimization-engine.md) | Phase 1–2 | `src/engine/optimization/{base,registry,mvo,min_var,risk_parity,...}.py` | `tests/optimization/test_{mvo,min_var,risk_parity,infeasible}.py` |
| [05-strategy-evaluation.md](../04-modules/05-strategy-evaluation.md) | Phase 1 | `src/engine/evaluation/{backtest,costs,metrics,benchmark,report}.py` | `tests/evaluation/test_{backtest,no_lookahead,metrics_golden}.py` |
| [06-experiment-management.md](../04-modules/06-experiment-management.md) | Phase 1–3 | `src/engine/experiments/{local_store,mlflow_store,compare}.py` | `tests/experiments/test_{local_store,compare,reproducibility}.py` |
