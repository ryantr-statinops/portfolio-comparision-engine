# Vision and Scope

## Vision

PortfolioLab is a **Quant Portfolio Research Engine** for building, testing, comparing, and evaluating multiple quantitative portfolio management methods within a single framework.

The goal is not to ship a single forecasting model or a single portfolio optimization algorithm, but to provide a **modular, extensible, and reproducible research environment** delivered as a Python library and CLI (notebook-friendly).

## What users can do

- Import market data from multiple sources.
- Experiment with multiple return-forecasting methods.
- Experiment with multiple volatility and risk-modeling methods.
- Combine the above with multiple portfolio optimization algorithms.
- Backtest and evaluate strategy performance.
- Compare results across methods and experiments systematically.

## In scope

- A pluggable pipeline: data -> (optional) forecasting / risk modeling -> optimization -> backtesting -> evaluation -> experiment tracking.
- Independent, swappable implementations behind stable contracts.
- Multi-asset portfolios (no asset- or dataset-specific logic in core modules).
- Reproducible local runs (Python library + CLI, optional Jupyter notebooks).
- Reproducible experiments (config + data version + code/model version + parameters + metrics + artifacts).
- Strategy comparison on the same dataset and evaluation conditions.

## Out of scope (current direction)

- Live trading, order routing, or broker integration.
- A single "best" built-in strategy or model.
- Hardcoded support for a specific ticker, market, or data provider.
- Black-box results that cannot be reproduced from recorded inputs and configuration.
- Web UI/dashboard, REST platform service, or multi-user hosted deployment.

## Target users

- Quant researchers / students exploring portfolio construction methods.
- Developers extending the engine with new estimators or optimizers.
- Anyone who needs to compare portfolio strategies under controlled, repeatable conditions.

## Core product philosophy

PortfolioLab is not a forecasting model, not a portfolio optimizer, and not a backtesting tool alone. It is a quantitative research environment where users can:

1. Replace models and algorithms independently.
2. Combine multiple quantitative methods.
3. Run experiments on the same dataset and evaluation conditions.
4. Compare results systematically.
5. Extend the system without rewriting the whole pipeline.
