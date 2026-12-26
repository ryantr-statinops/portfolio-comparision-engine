# Data Flow

## End-to-end workflow

```
Market Data (CSV/Parquet/API)
        │
        ▼
[01 Data Management]  validate → clean → align → compute returns
        │
        ├──────────────────────────────┐
        ▼                              ▼
[02 Forecasting Engine]        [03 Risk Modeling Engine]
  expected returns (mu)          vol / covariance (Sigma) / VaR-CVaR
        │                              │
        └──────────────┬───────────────┘
                       ▼
          [04 Portfolio Optimization]
            weights + optimization meta
                       │
                       ▼
          [05 Strategy Evaluation]
            backtest → metrics → comparison
                       │
                       ▼
          [06 Experiment Management]
            record config + data version + metrics + artifacts
```

## Stage details

### 1. Ingest & preprocess (required)
- Input: source reference (file path / provider config) + universe/date range.
- Process: load -> validate schema -> handle missing values/corporate actions policy -> align calendars -> compute returns.
- Output: canonical `PricePanel` / `ReturnPanel` (see data contracts).

### 2. Return estimation (optional)
- Input: `ReturnPanel` (+ horizon, params).
- Output: `ExpectedReturnVector` (`mu`) per asset, with horizon and metadata.
- Can be skipped: optimizer may use historical mean derived directly (configured as the estimator implementation).

### 3. Risk estimation (optional / configurable)
- Input: `ReturnPanel` (+ params).
- Output: `CovarianceMatrix` (`Sigma`), and optionally volatility / correlation / VaR / CVaR.
- Can be skipped only when the chosen optimizer does not require it and an alternative risk input is supplied.

### 4. Portfolio optimization (required for an optimization experiment)
- Input: `mu` (optional per optimizer), `Sigma` (optional per optimizer), constraints, portfolio config.
- Output: `PortfolioWeights` + expected return/risk + solver metadata.
- Optimizer declares which inputs are required (e.g., Min-Var needs `Sigma` but not `mu`).

### 5. Backtesting & evaluation (required for strategy comparison)
- Input: price/return panel + strategy spec (how to produce weights over time) + backtest config (rebalance freq, costs, benchmark).
- Process: rolling/periodic rebalance -> apply weights -> compute portfolio returns -> compute metrics.
- Output: equity curve, drawdown series, metrics table, benchmark comparison.

### 6. Experiment tracking (required for reproducible runs)
- Input: resolved config + data version + component versions + metrics + artifacts.
- Output: immutable run record (local files / MLflow tracking with file store or SQLite backend).

## Key flow rules

- **Forecasting and Risk Modeling are independently toggleable.** Either, both, or neither (historical direct) may feed the optimizer.
- **Optimizer may use historical data directly** via a historical estimator implementation; no hard dependency on an ML forecasting engine.
- **Single source of truth for data.** Downstream modules consume the canonical panel produced by Module 01, not raw vendor files.
- **No look-ahead.** Backtest and rolling estimation must use only information available at or before the decision timestamp.
- **Configuration drives wiring.** The pipeline runner reads an experiment spec and resolves which implementations run at each stage.
- **Reporting is local.** Visualization and reports are matplotlib figures and DataFrame/CSV/Markdown artifacts (no web dashboard).
