# Roadmap

Phased delivery plan. Each phase produces usable, testable capability while preserving the core contracts.

## Phase 1 — MVP (runnable research loop)

**Goal:** end-to-end pipeline on historical data with swappable optimizers.

- Data ingestion (CSV/Parquet) + validation + preprocessing.
- Canonical price/return panels + data version manifest.
- Optimizers: Mean-Variance, Minimum Variance, Risk Parity.
- Historical backtesting (rebalance + transaction costs).
- Performance metrics: return, vol, Sharpe, Sortino, Max Drawdown, Calmar, VaR/CVaR.
- Basic strategy comparison (side-by-side metrics).
- Local run records (config + metrics + artifacts).
- Contracts + registry pattern enforced from day one.

**Exit criteria:** a user can run two optimizer configs on the same dataset and compare metrics reproducibly.

## Phase 2 — Quant Research Expansion

**Goal:** pluggable forecasting and risk modeling, richer optimization.

- Forecasting Engine: Historical Mean, ARIMA, XGBoost, scikit-learn, PyTorch models.
- Risk Modeling: EWMA, GARCH, LSTM, Sample/ Ledoit-Wolf / DCC-GARCH.
- Additional optimizers: HRP, Black-Litterman, CVaR optimization.
- Advanced constraints (sector/group bounds, turnover).
- Expanded benchmark and comparison tooling.

**Exit criteria:** a user can swap return/risk estimators independently and compare their impact on the same optimizer.

## Phase 3 — Research Platform

**Goal:** full experiment platform with tracking and visualization.

- MLflow integration (params/metrics/artifacts).
- Experiment comparison UI/workflows.
- Model and dataset versioning integrated end-to-end.
- Plugin-based registration for third-party implementations.
- Reproducible experiment execution (pinned env + data).
- Advanced visualization (Plotly): allocation, equity, drawdown, risk contribution.
- Frontend (React + TypeScript) + FastAPI backend.

**Exit criteria:** experiments are discoverable, comparable, and reproducible through the platform UI/API.

## Cross-cutting (all phases)

- Contract tests for every implementation.
- No hardcoded assets/datasets/providers.
- ADRs for contract/tech decisions.
- Docs kept in sync with behavior.
