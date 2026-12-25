# Module Contracts

This document defines the **stable contracts** that make implementations interchangeable. Contracts are normative.

## General conventions

- **Identifiers:** `asset_id` is a string (ticker/symbol) unique within a dataset.
- **Time index:** `date` is a timezone-normalized date/timestamp (see `03-data-contracts/market-data-schema.md`). Series are sorted ascending.
- **Alignment:** All vector/matrix inputs to an optimizer must share the same asset order. Contracts use explicit `asset_ids` to make order unambiguous.
- **Frequency:** Declared in metadata (`daily`, `weekly`, `monthly`). Annualization factors derive from frequency.
- **No side effects:** Compute modules return data; they do not write files or mutate global state. Persistence is handled by orchestration/experiment management.
- **Metadata:** Every output includes `method` (implementation name), `params` (resolved), and `generated_at` (UTC ISO-8601).

---

## 1. Data Management contract

### Input
- `DataSourceConfig`: provider/type (`csv|parquet|api`), location/connection, read options.
- `UniverseSpec`: list of `asset_id`s (or selector) + date range.

### Output
- `PricePanel`: tabular, indexed by `date`, columns = `asset_id`s (or a long-form equivalent normalized to this), values = adjusted price (float). Plus metadata: `frequency`, `currency` (optional), `data_version`.
- `ReturnPanel`: same shape as price panel but values are returns; metadata includes `return_type` (`simple|log`) and `data_version`.
- `ValidationReport`: pass/fail, issues (missingness, duplicates, non-positive prices, gaps).

### Invariants
- No duplicate (date, asset) rows.
- Prices > 0 when `adj_close` is used.
- Return panel aligned to price panel universe and calendar.

---

## 2. Forecasting Engine contract (Return Estimator)

### Interface
`estimate_returns(returns: ReturnPanel, config: ReturnEstimatorConfig) -> ExpectedReturnResult`

### Input
- `ReturnPanel` (historical returns).
- `ReturnEstimatorConfig`: `name`, `horizon`, `params` (implementation-specific).

### Output (`ExpectedReturnResult`)
- `mu`: mapping/series `asset_id -> expected_return` (per horizon, not annualized unless declared).
- `horizon`: e.g., `1D`, `21D`.
- `asset_ids`: ordered list matching `mu`.
- `confidence` (optional): per-asset uncertainty (std/interval), when supported.
- `metadata`: `method`, `params`, `train_window`, `generated_at`.

### Invariants
- `mu` contains exactly the requested universe (or declares dropped assets explicitly).
- No NaN/inf in `mu` unless flagged invalid.

---

## 3. Risk Modeling Engine contract

### 3a. Volatility / Covariance Estimator
`estimate_covariance(returns: ReturnPanel, config: CovarianceEstimatorConfig) -> CovarianceResult`

**Output (`CovarianceResult`):**
- `cov`: covariance matrix (N x N), with `asset_ids` row/column labels in the same order.
- `volatility` (optional): per-asset vol vector.
- `correlation` (optional): correlation matrix.
- `frequency` / `annualized`: whether values are annualized.
- `metadata`: `method`, `params`, `window`, `generated_at`.

**Invariants:** symmetric; PSD (or estimator documents/flags adjustment); no NaN/inf; labels match universe.

### 3b. Tail Risk (VaR / CVaR)
`estimate_tail_risk(returns: ReturnPanel | PortfolioReturns, config: TailRiskConfig) -> TailRiskResult`

**Output:** `var`, `cvar` at configured confidence level(s) (e.g., 0.95, 0.99), method metadata.

---

## 4. Portfolio Optimization Engine contract

### Interface
`optimize(inputs: OptimizationInput, config: OptimizerConfig) -> OptimizationResult`

### Input (`OptimizationInput`)
- `asset_ids`: ordered universe.
- `mu` (optional): expected returns aligned to `asset_ids` (required by some optimizers).
- `cov` (optional): covariance matrix aligned to `asset_ids` (required by some optimizers).
- `constraints`: see below.
- `current_weights` (optional): for turnover/transaction-cost-aware optimization.

### Constraints (composable)
- `long_only`: bool (default true).
- `weight_bounds`: per-asset `(min, max)` or global.
- `budget`: sum(weights) = 1.0 (default).
- `max_weight` / `min_weight`.
- `sector_or_group_bounds` (optional, extensible).
- `turnover_limit` (optional).

### Output (`OptimizationResult`)
- `weights`: mapping/series `asset_id -> weight` (sums to budget within tolerance).
- `asset_ids`: ordered list.
- `expected_return` (optional): portfolio expected return.
- `expected_risk` (optional): portfolio volatility/risk.
- `solver_status`: `optimal|feasible|infeasible|error`.
- `metadata`: `method`, `params`, `constraints`, `generated_at`.

### Invariants
- Weights aligned to `asset_ids`, finite.
- Budget respected within tolerance (e.g., 1e-6).
- Bounds respected when `solver_status` is optimal/feasible.
- Optimizer declares its required inputs; runner validates before calling.

---

## 5. Strategy Evaluation contract

### Interface
`evaluate(strategy: StrategySpec, data: ReturnPanel/PricePanel, config: BacktestConfig) -> EvaluationResult`

### Input
- `StrategySpec`: how weights are produced (an optimizer + estimator pipeline config, or a static weights provider) + rebalance rule.
- `BacktestConfig`: `start`, `end`, `rebalance_frequency`, `transaction_cost_bps`, `slippage_bps` (optional), `benchmark` (optional), `initial_capital` (optional).

### Output (`EvaluationResult`)
- `equity_curve`: time series.
- `portfolio_returns`: time series.
- `drawdown_curve`: time series.
- `weights_history`: weights per rebalance date.
- `metrics`: `MetricsReport` (see metrics catalog).
- `benchmark_metrics` (optional) and comparison.
- `metadata`: config, data version, generated_at.

### Invariants
- No look-ahead: weights decided at rebalance time use data available up to that time.
- Metrics computed from the produced return series (single source of truth).

---

## 6. Experiment Management contract

### Interface
`record(run: ExperimentRun) -> RunRecord` / `compare(run_ids) -> ComparisonReport`

### Input (`ExperimentRun`)
- `experiment_name`, `run_id` (unique).
- `config`: full resolved config (data, components, params, backtest).
- `data_version`.
- `code_version` (git commit/tag) and component versions.
- `random_seed` (if applicable).
- `metrics`.
- `artifacts`: references/paths to produced objects.
- `status`, `started_at`, `finished_at`.

### Output
- Persisted `RunRecord` queryable by run_id / experiment / tags.
- `ComparisonReport`: side-by-side metrics/params across runs.

### Invariants
- Run records are immutable once finalized.
- A run is reproducible if its config + data version + code version are resolvable.

---

## Error / validation behavior

- Validate contracts at module boundaries (fail fast with clear error).
- Invalid input => typed validation error (not silent NaN propagation).
- Infeasible optimization => return `solver_status=infeasible` with diagnostics; do not fabricate weights.
