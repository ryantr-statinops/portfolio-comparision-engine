# PortfolioLab

**PortfolioLab** is a modular, extensible, and reproducible Quant Portfolio Research Platform for building, testing, comparing, and evaluating quantitative portfolio management methods within a single framework.

> Core direction: a modular, extensible, and reproducible platform for quantitative portfolio research and strategy comparison.

## Why PortfolioLab

PortfolioLab is not a single forecasting model, not a single portfolio optimizer, and not a standalone backtesting script. It is a research environment where you can:

1. Replace models and algorithms independently.
2. Combine multiple quantitative methods.
3. Run experiments on the same dataset and evaluation conditions.
4. Compare results systematically.
5. Extend the system without rewriting the whole pipeline.

## What you can do

- Import market data from multiple sources (CSV / Parquet / API).
- Experiment with multiple return-forecasting methods.
- Experiment with multiple volatility and risk-modeling methods.
- Combine estimators with multiple portfolio optimization algorithms.
- Backtest and evaluate strategy performance.
- Compare results across methods and experiments.

## Architecture (high level)

```text
Market Data
  -> Data Processing
  -> Return Estimation (optional)
  -> Risk Estimation (optional)
  -> Portfolio Optimization
  -> Portfolio Weights
  -> Backtesting
  -> Performance Evaluation
  -> Strategy Comparison
  -> Experiment Tracking
```

Forecasting and Risk Modeling can be toggled independently. The optimizer can consume historical estimates directly (no hard dependency on an ML forecaster).

## Core modules

| Module | Responsibility |
|---|---|
| 01. Data Management | Ingestion, validation, preprocessing, canonical price/return panels |
| 02. Forecasting Engine | Expected return estimation (`mu`), multi-horizon, model comparison |
| 03. Risk Modeling Engine | Volatility/covariance/correlation, VaR/CVaR |
| 04. Portfolio Optimization Engine | Portfolio weights under constraints (core module) |
| 05. Strategy Evaluation | Backtesting, metrics, drawdown, benchmark comparison |
| 06. Experiment Management | Tracking, versioning, comparison, reproducibility |

## Pluggable implementations (planned)

| Component | Examples |
|---|---|
| Return Estimator | Historical Mean, ARIMA, XGBoost, scikit-learn, PyTorch |
| Volatility / Covariance | EWMA, GARCH, LSTM, Sample, Ledoit-Wolf, DCC-GARCH |
| Optimizer | Mean-Variance, Min-Variance, Risk Parity, HRP, Black-Litterman, CVaR |
| Evaluator | Sharpe, Sortino, Calmar, Max Drawdown, VaR, CVaR |

Implementations are swappable behind stable contracts — changing one must not require editing other modules.

## Design principles

- **Modularity** — each component is independent with a single responsibility and a clear interface.
- **Interchangeability** — replace any implementation without changing dependent components.
- **Input/Output independence** — standardized schemas; no hardcoded tickers, datasets, providers, models, or optimizers.
- **Reproducibility** — every experiment records data version, config, code/model version, seed, metrics, and artifacts.

## Repository layout

```text
.
├── README.md
└── docs/                       # Source of truth (specs & contracts)
    ├── README.md               # Docs index & reading order
    ├── 01-overview/            # Vision, principles, glossary
    ├── 02-architecture/        # System design, data flow, module contracts
    ├── 03-data-contracts/      # Market data schema, dataset versioning
    ├── 04-modules/             # Per-module specs (01-06)
    ├── 05-experiments/         # Experiment spec, reproducibility, metrics catalog
    ├── 06-guides/              # Getting started, configuration, development guide
    ├── 07-decisions/           # Architecture Decision Records (ADRs)
    └── 08-roadmap/             # Phased delivery plan
```

## Documentation

Start at [`docs/README.md`](docs/README.md). Key references:

- [Vision & scope](docs/01-overview/vision-and-scope.md)
- [Design principles](docs/01-overview/design-principles.md)
- [Module contracts (normative)](docs/02-architecture/module-contracts.md)
- [Market data schema](docs/03-data-contracts/market-data-schema.md)
- [Experiment spec](docs/05-experiments/experiment-spec.md)
- [Metrics catalog](docs/05-experiments/metrics-catalog.md)
- [Roadmap](docs/08-roadmap/roadmap.md)

## Roadmap

- **Phase 1 — MVP:** data ingestion/validation, MVO + Min-Var + Risk Parity, backtesting, core metrics, basic comparison.
- **Phase 2 — Quant Research Expansion:** forecasting engine, volatility/covariance modeling, HRP/Black-Litterman/CVaR, advanced constraints.
- **Phase 3 — Research Platform:** MLflow integration, experiment comparison, versioning, plugin architecture, React + FastAPI UI.

See the full plan in [`docs/08-roadmap/roadmap.md`](docs/08-roadmap/roadmap.md).

## Technology stack (planned)

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript |
| Visualization | Plotly |
| Backend API | FastAPI |
| Quant Computing | Python, NumPy, Pandas, SciPy |
| Forecasting | Statsmodels, Scikit-learn, PyTorch |
| Optimization | CVXPY, PyPortfolioOpt |
| Experiment Tracking | MLflow |
| Data Validation | Pandera |
| Database | PostgreSQL |
| Analytical Storage | DuckDB + Parquet |
| Data Pipeline | Prefect |
| Testing | Pytest |
| Deployment | Docker |

## Status

Documentation/spec phase. Implementation will follow the roadmap starting with the Phase 1 MVP.

## License

TBD.
