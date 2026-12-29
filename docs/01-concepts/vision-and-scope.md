---
id: overview-vision-scope
title: "Vision and Scope"
status: normative
phase: phase-1
target_src: src/engine/
---

# Vision and Scope

## Vision

PortfolioLab is a **Quant Portfolio Research Engine** for building, testing, comparing, and evaluating multiple quantitative portfolio management methods within a single framework.

The goal is not to ship a single forecasting model or a single portfolio optimization algorithm, but to provide a **modular, extensible, and reproducible research environment** delivered as a Python library (`src/engine/`) and CLI (`portfoliolab`, notebook-friendly).

## System Context (C4 Level 1)

```mermaid
C4Context
    title PortfolioLab — System Context
    Person(researcher, "Quant Researcher", "Configures experiments, compares strategies via CLI or notebooks")
    Person(contributor, "Module Contributor", "Implements custom estimators, optimizers, or metrics")
    System(portfoliolab, "PortfolioLab Engine", "In-process Python research engine (src/engine/)")
    System_Ext(market_data, "Market Data Sources", "Local CSV/Parquet files or external APIs")
    System_Ext(tracking, "Local Tracking / MLflow", "File store, SQLite backend, and artifact directory")

    Rel(researcher, portfoliolab, "Runs YAML specs & inspects reports")
    Rel(contributor, portfoliolab, "Registers implementations via contracts")
    Rel(portfoliolab, market_data, "Ingests & versions price panels")
    Rel(portfoliolab, tracking, "Persists immutable runs & artifacts")
```

## Scope Boundaries

| In Scope | Out of Scope (Current Direction) |
|---|---|
| Pluggable pipeline: data → optional forecast/risk → optimization → backtest → tracking | Live trading, order routing, or broker integration |
| Independent, swappable implementations behind normative contracts | A single "best" built-in strategy or model |
| Multi-asset portfolios (zero hardcoded tickers/datasets/providers) | Hardcoded support for a specific market or vendor |
| Reproducible local runs (`src/engine/` library + CLI + notebooks) | Web UI/dashboard, REST platform service, or multi-user SaaS |
| Strategy comparison under identical dataset, calendar, and cost rules | Black-box results unreproducible from recorded config + data |

## Target Users

- **Quant researchers / students** exploring and benchmarking portfolio construction methods.
- **Developers** extending the engine with new return estimators, risk models, or optimizers.
- **Practitioners** needing repeatable, auditable strategy comparisons.

## Core Product Philosophy

PortfolioLab is not a forecasting model, not a portfolio optimizer, and not a backtesting script alone. It is a research environment where users can:

1. Replace models and algorithms independently.
2. Combine multiple quantitative methods.
3. Run experiments on the same dataset and evaluation conditions.
4. Compare results systematically.
5. Extend the system without rewriting the pipeline.
