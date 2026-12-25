# Glossary

Canonical terms used across PortfolioLab docs and code.

| Term | Definition |
|---|---|
| **Asset** | A tradable instrument identified by a stable `asset_id`/ticker symbol within a dataset. |
| **Universe** | The set of assets eligible for a given experiment/optimization run. |
| **Price** | A market price series per asset. Default convention: adjusted close (`adj_close`) unless explicitly stated. |
| **Return** | Percentage change of price over a period. Default: simple return; log return allowed when declared in config. |
| **Expected Return** | The forecasted/estimated mean return per asset over a defined horizon (the `mu` vector). |
| **Risk** | Uncertainty of returns, represented by volatility, covariance, VaR/CVaR, etc. |
| **Covariance Matrix** | Asset-by-asset covariance of returns (the `Sigma` matrix), symmetric positive semi-definite (PSD) in valid form. |
| **Volatility** | Standard deviation of returns (per-asset or portfolio-level), annualized when reported as a metric unless noted. |
| **Horizon** | The forward period a forecast/estimate targets (e.g., 1 day, 21 trading days). |
| **Rebalancing** | Recomputing and applying target portfolio weights on a schedule (e.g., monthly, quarterly). |
| **Portfolio Weights** | Allocation vector per asset summing to 1.0 (long-only default); constraints may allow other bounds. |
| **Optimizer** | A module that computes portfolio weights from inputs (returns/covariance/constraints). |
| **Backtest** | Simulation of a strategy over historical data using a defined rebalancing/cost model. |
| **Benchmark** | A reference strategy (e.g., equal-weight, buy-and-hold index) used for comparison. |
| **Metric** | A quantitative measure of performance/risk (Sharpe, Max Drawdown, etc.). |
| **Experiment** | A single, recorded run: dataset + component selections + configs + results + metrics + artifacts. |
| **Artifact** | A file/object produced by a run (weights table, forecast, covariance matrix, plot, report). |
| **Data Version** | An immutable identifier for an input dataset/snapshot (hash or version id). |
| **Contract** | The standardized input/output schema and invariants a module role must honor. |
| **Implementation** | A concrete algorithm/model fulfilling a module role contract (e.g., `LedoitWolf` for Covariance Estimator). |
| **Pipeline** | The orchestrated end-to-end flow from data ingestion through evaluation and tracking. |