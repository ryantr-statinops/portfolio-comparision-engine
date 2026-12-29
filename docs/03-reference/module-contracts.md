---
id: arch-module-contracts
title: "Module Contracts (Normative)"
status: normative
phase: phase-1
target_src: src/engine/contracts/
depends_on:
  - docs/01-concepts/design-principles.md
  - docs/03-reference/data/market-data-schema.md
---

# Module Contracts

> [!IMPORTANT]
> This document defines the **normative Python contracts** (`src/engine/contracts/`) that make all implementations interchangeable.

## Contract Overview

```mermaid
classDiagram
    class PricePanel {
        +DataFrame prices
        +str frequency
        +str data_version
    }
    class ReturnPanel {
        +DataFrame returns
        +str return_type
        +str frequency
        +str data_version
    }
    class ExpectedReturnResult {
        +list~str~ asset_ids
        +Series mu
        +str horizon
        +dict metadata
    }
    class CovarianceResult {
        +list~str~ asset_ids
        +DataFrame cov
        +bool annualized
        +dict metadata
    }
    class OptimizationInput {
        +list~str~ asset_ids
        +Series mu
        +DataFrame cov
        +OptimizationConstraints constraints
    }
    class OptimizationResult {
        +list~str~ asset_ids
        +Series weights
        +str solver_status
        +dict metadata
    }
    PricePanel --> ReturnPanel : derives
    ReturnPanel --> ExpectedReturnResult : 02 Forecasting
    ReturnPanel --> CovarianceResult : 03 Risk
    ExpectedReturnResult --> OptimizationInput
    CovarianceResult --> OptimizationInput
    OptimizationInput --> OptimizationResult : 04 Optimizer
```

## General Conventions

- **Identifiers:** `asset_id` is a non-empty `str` unique within a dataset.
- **Time index:** `date` is UTC-normalized, sorted ascending, with no duplicates.
- **Alignment:** All vectors/matrices entering `04` must share identical `asset_ids` ordering.
- **No side effects:** Compute modules (`02`–`05`) never write files or mutate global state.
- **Metadata:** Every result carries `method`, `params` (resolved), and `generated_at` (UTC ISO-8601).

---

## 1. Data Management Contract (`src/engine/contracts/data.py`)

```python
class DataLoaderProtocol(Protocol):
    name: str
    def load(self, source: DataSourceConfig, universe: UniverseSpec) -> tuple[PricePanel, ReturnPanel, ValidationReport]: ...
```

- **Outputs:**
  - `PricePanel`: `prices: pd.DataFrame` (index=`date`, cols=`asset_ids`, values > 0), `frequency`, `currency`, `data_version`.
  - `ReturnPanel`: `returns: pd.DataFrame` aligned to `PricePanel`, `return_type: Literal["simple", "log"]`, `frequency`, `data_version`.
  - `ValidationReport`: `passed: bool`, `issues: list[ValidationIssue]`.
- **Invariants:** No duplicate `(date, asset_id)`, dates strictly ascending, finite prices `> 0`.

---

## 2. Forecasting Engine Contract (`src/engine/contracts/estimators.py`)

```python
class ReturnEstimatorProtocol(Protocol):
    name: str
    def estimate_returns(self, returns: ReturnPanel, config: ReturnEstimatorConfig) -> ExpectedReturnResult: ...
```

- **Config:** `ReturnEstimatorConfig(name: str, horizon: str, params: dict[str, Any])` — `horizon` is top-level (e.g., `"21D"`).
- **Output (`ExpectedReturnResult`):** `asset_ids`, `mu` (`asset_id -> float`), `horizon`, optional `confidence`, `metadata`.
- **Invariants:** `mu` matches requested `asset_ids` (or declares dropped assets explicitly); no `NaN`/`inf`.

---

## 3. Risk Modeling Engine Contract (`src/engine/contracts/estimators.py`)

```python
class CovarianceEstimatorProtocol(Protocol):
    name: str
    def estimate_covariance(self, returns: ReturnPanel, config: CovarianceEstimatorConfig) -> CovarianceResult: ...

class TailRiskEstimatorProtocol(Protocol):
    name: str
    def estimate_tail_risk(self, returns: ReturnPanel | pd.Series, config: TailRiskConfig) -> TailRiskResult: ...
```

- **Covariance Output (`CovarianceResult`):** `asset_ids`, `cov` ($N \times N$ matrix), optional `volatility`, optional `correlation`, `frequency`, `annualized: bool`, `metadata`.
- **Invariants:** $\Sigma$ is symmetric and positive semi-definite (PSD); if near-PSD projection is applied, `metadata["psd_adjusted"] = True`. No `NaN`/`inf`.

---

## 4. Portfolio Optimization Engine Contract (`src/engine/contracts/optimization.py`)

```python
class OptimizerProtocol(Protocol):
    name: str
    requires_mu: bool
    requires_cov: bool
    def optimize(self, inputs: OptimizationInput, config: OptimizerConfig) -> OptimizationResult: ...
```

- **Input (`OptimizationInput`):** `asset_ids`, `mu` (optional), `cov` (optional), `constraints: OptimizationConstraints` (`long_only`, `budget=1.0`, `min_weight`, `max_weight`, `weight_bounds`, `sector_bounds`, `turnover_limit`), `current_weights` (optional).
- **Output (`OptimizationResult`):** `asset_ids`, `weights` (`asset_id -> float`), `expected_return`, `expected_risk`, `solver_status: Literal["optimal", "feasible", "infeasible", "error"]`, `metadata`.
- **Invariants:** Finite weights aligned to `asset_ids`; $|\sum w_i - \text{budget}| \le 10^{-6}$; bounds respected when `optimal|feasible`. Never fabricate weights on `infeasible`.

---

## 5. Strategy Evaluation Contract (`src/engine/contracts/evaluation.py`)

```python
class StrategySpec(BaseModel):
    name: str
    return_estimator: ReturnEstimatorConfig | None = None
    covariance_estimator: CovarianceEstimatorConfig | None = None
    optimizer: OptimizerConfig
    warm_up_window: int = 252  # minimum observations before first rebalance

class EvaluatorProtocol(Protocol):
    def evaluate(self, strategy: StrategySpec, data: PricePanel | ReturnPanel, config: BacktestConfig) -> EvaluationResult: ...
```

- **BacktestConfig:** `start`, `end`, `rebalance_frequency`, `transaction_cost_bps`, `slippage_bps`, `benchmark`, `initial_capital`.
- **Output (`EvaluationResult`):** `equity_curve`, `portfolio_returns`, `drawdown_curve`, `weights_history`, `metrics: MetricsReport`, `benchmark_metrics`, `metadata`.
- **Invariants:** Strictly no look-ahead (`slice <= t`); `data.start` must accommodate `warm_up_window` prior to `backtest.start`.

---

## 6. Experiment Management Contract (`src/engine/contracts/experiments.py`)

```python
class ExperimentTrackerProtocol(Protocol):
    def record(self, run: ExperimentRun) -> RunRecord: ...
    def compare(self, run_ids: list[str]) -> ComparisonReport: ...
```

- **Input (`ExperimentRun`):** `experiment_name`, `run_id`, `resolved_config`, `data_version`, `code_version` (git SHA), `seed`, `metrics`, `artifacts`, `status`, `started_at`, `finished_at`.
- **Invariants:** Finalized `RunRecord` is immutable; re-runs generate a new `run_id`.

---

## 7. Error Taxonomy (`src/engine/contracts/errors.py`)

All boundary failures raise typed subclasses of `EngineError` instead of propagating silent `NaN`s:

| Exception Class | Raised By | Meaning |
|---|---|---|
| `EngineError` | Any module | Base exception for all engine errors |
| `ContractValidationError` | `01`–`06`, `config` | Schema violation, `NaN`/`inf`, misaligned `asset_ids` |
| `DataIngestionError` | `01` | Unreadable source, missing columns, non-positive prices |
| `InsufficientHistoryError` | `02`, `03`, `05` | Window shorter than required `min_periods` / `warm_up_window` |
| `InfeasibleOptimizationError` | `04` (optional strict mode) | Constraints cannot be satisfied (default returns `solver_status="infeasible"`) |
| `RegistryLookupError` | `pipeline/registry` | Unknown estimator/optimizer key in config |
