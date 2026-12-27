# PortfolioLab

**PortfolioLab** is a modular, extensible, and reproducible quantitative portfolio research engine for building, testing, comparing, and evaluating portfolio management methods within a single framework.

> Core direction: a modular, extensible, and reproducible engine for quantitative portfolio research and strategy comparison (Python library + CLI, notebook-friendly).

## Why PortfolioLab

PortfolioLab is not a single forecasting model, not a single portfolio optimizer, and not a standalone backtesting script. It is a research engine where you can:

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
- Compare results across methods and experiments via Python API, CLI, or notebooks.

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
  -> Experiment Tracking (local / MLflow)
```

Forecasting and Risk Modeling can be toggled independently. The optimizer can consume historical estimates directly (no hard dependency on an ML forecaster). The engine runs in-process and emits DataFrame/report/matplotlib artifacts.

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
└── docs/                       # Source of truth (SDD specs & contracts -> src/engine/)
    ├── README.md               # Docs hub, Diátaxis reading paths & status matrix
    ├── _templates/             # SDD module spec template & GFM conventions
    ├── 01-overview/            # Vision (C4Context), design principles, glossary
    ├── 02-architecture/        # System design (C4Container), data flow, contracts, traceability matrix
    ├── 03-data-contracts/      # Market data schema (LaTeX) & dataset versioning (ER diagram)
    ├── 04-modules/             # Per-module SDD specs (01-06 -> src/engine/*)
    ├── 05-experiments/         # Experiment YAML spec, reproducibility, LaTeX metrics catalog
    ├── 06-guides/              # Getting started, configuration, development guide
    ├── 07-decisions/           # Architecture Decision Records (ADRs 0001-0003)
    └── 08-roadmap/             # Phased delivery plan
```

## Documentation

Start at [`docs/README.md`](docs/README.md). Key references:

- [Vision & scope](docs/01-overview/vision-and-scope.md)
- [Design principles](docs/01-overview/design-principles.md)
- [Module contracts (normative)](docs/02-architecture/module-contracts.md)
- [Traceability matrix (`docs/` ↔ `src/engine/`)](docs/02-architecture/traceability-matrix.md)
- [Market data schema](docs/03-data-contracts/market-data-schema.md)
- [Experiment spec](docs/05-experiments/experiment-spec.md)
- [Metrics catalog](docs/05-experiments/metrics-catalog.md)
- [Roadmap](docs/08-roadmap/roadmap.md)

## Roadmap

- **Phase 1 — MVP:** data ingestion/validation, MVO + Min-Var + Risk Parity, backtesting, core metrics, basic comparison (CLI/library, local artifacts).
- **Phase 2 — Quant Research Expansion:** forecasting engine, volatility/covariance modeling, HRP/Black-Litterman/CVaR, advanced constraints, optional DuckDB analytics.
- **Phase 3 — Engine maturity & tracking:** MLflow integration (file store/SQLite backend), comparison workflows, versioning, plugin architecture, matplotlib reporting.

See the full plan in [`docs/08-roadmap/roadmap.md`](docs/08-roadmap/roadmap.md).

## Technology stack (planned)

| Layer | Technology |
|---|---|
| Language / Runtime | Python |
| Quant Computing | NumPy, Pandas, SciPy |
| Forecasting | statsmodels, scikit-learn, PyTorch (optional) |
| Optimization | CVXPY, PyPortfolioOpt |
| Data Validation | Pandera |
| Data / Storage | Parquet + manifests (source of truth); DuckDB embedded analytics (optional) |
| Experiment Tracking | MLflow (optional; file store or SQLite backend) |
| Visualization / Reporting | matplotlib (plots), DataFrame/CSV/Markdown reports |
| Testing | Pytest |

## Status

Documentation/spec phase. Implementation will follow the roadmap starting with the Phase 1 MVP.

## License

TBD.
