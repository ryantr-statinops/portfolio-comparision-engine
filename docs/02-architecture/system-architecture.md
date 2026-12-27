---
id: arch-system
title: "System Architecture"
status: normative
phase: phase-1
target_src: src/engine/
depends_on:
  - docs/01-overview/design-principles.md
---

# System Architecture

## Overview

PortfolioLab is an **in-process Python research engine** (`src/engine/`) organized as a linear-but-configurable pipeline of independent modules. Each module adheres to a stable contract in [`module-contracts.md`](module-contracts.md); concrete implementations are resolved at runtime via configuration and registry.

## Container View (C4 Level 2)

```mermaid
C4Container
    title PortfolioLab — In-Process Engine Containers
    Person(user, "Researcher", "CLI / Python API / Jupyter")

    Container_Boundary(engine, "src/engine/ (In-Process Python)") {
        Container(cli, "CLI & Config", "cli/, config/", "Parses YAML specs and validates schemas")
        Container(pipeline, "Orchestrator & Registry", "pipeline/", "Resolves implementations and wires I/O")
        Container(modules, "Domain Modules (01–06)", "data/, forecasting/, risk/, optimization/, evaluation/, experiments/", "Pure domain compute behind contracts")
        Container(contracts, "Normative Contracts", "contracts/", "Shared DTOs, Protocols, Error Taxonomy")
    }

    ContainerDb(storage, "Local Data & Artifacts", "Parquet + Manifests + Runs", "Canonical panels, weights, plots, MLflow store")

    Rel(user, cli, "Invokes")
    Rel(cli, pipeline, "Passes resolved config")
    Rel(pipeline, modules, "Executes via Protocols")
    Rel(modules, contracts, "Imports DTOs & Protocols")
    Rel(modules, storage, "Reads/writes via Data & Experiment stores")
```

## Module Boundaries

| Module | Package (`src/engine/`) | Owns | Does NOT Own |
|---|---|---|---|
| 01. Data Management | `data/` | Ingestion, validation, alignment, returns, manifests | Forecasting, risk math, optimization |
| 02. Forecasting Engine | `forecasting/` | Expected return models ($\mu$) | Covariance/risk, weights, backtest |
| 03. Risk Modeling Engine | `risk/` | Volatility, covariance ($\Sigma$), correlation, VaR/CVaR | Return forecasting, weights, backtest |
| 04. Portfolio Optimization | `optimization/` | Weight solvers & constraint handling | Data fetching, forecasting, backtest loop |
| 05. Strategy Evaluation | `evaluation/` | Rolling backtest loop, costs, metrics, comparison | Model training, optimization math |
| 06. Experiment Management | `experiments/` | Run records, comparison reports, artifact tracking | Domain math (delegates to 01–05) |

## Dependency Boundaries & Rules

```mermaid
flowchart TB
    subgraph Orchestration["Orchestration Layer (src/engine/pipeline, cli, config)"]
        Runner["Pipeline Runner & Registry"]
    end

    subgraph Domain["Domain Modules (No lateral imports)"]
        M01["01. data/"]
        M02["02. forecasting/"]
        M03["03. risk/"]
        M04["04. optimization/"]
        M05["05. evaluation/"]
        M06["06. experiments/"]
    end

    subgraph Shared["Shared Contracts (src/engine/contracts/)"]
        Contracts["Protocols, DTOs & EngineError"]
    end

    Runner --> Domain
    M01 --> Contracts
    M02 --> Contracts
    M03 --> Contracts
    M04 --> Contracts
    M05 --> Contracts
    M06 --> Contracts
```

1. **Downward-only data flow:** Modules consume upstream outputs via `contracts/`; they never import upstream module internals.
2. **No lateral coupling:** `forecasting/` (`02`) and `risk/` (`03`) never import each other; both feed `optimization/` (`04`).
3. **Optimizer is input-agnostic:** `optimization/` accepts $\mu$ and/or $\Sigma$ regardless of whether they came from historical estimates or ML models.
4. **Orchestrator wires, modules compute:** Only `pipeline/` resolves concrete implementations from the registry.

## Target Package Layout (`src/engine/`)

```text
src/engine/
├── __init__.py
├── contracts/        # Normative Protocols, Pydantic/dataclass DTOs, EngineError hierarchy
├── config/           # YAML loader, Pydantic config schema, resolved-config builder
├── pipeline/         # Orchestrator / runner / component registry
├── data/             # Module 01 — Ingestion, Pandera validation, preprocessing, store
├── forecasting/      # Module 02 — Return estimators (historical_mean, arima, ...)
├── risk/             # Module 03 — Covariance & tail risk (sample, ledoit_wolf, ewma, ...)
├── optimization/     # Module 04 — Optimizers (mean_variance, min_variance, risk_parity, ...)
├── evaluation/       # Module 05 — Backtest engine, cost model, metrics, benchmark
├── experiments/      # Module 06 — Local run store, MLflow backend, comparison
└── cli/              # CLI entrypoint (`portfoliolab`)
```

## Extensibility Mechanism (Registry)

- Each module role defines a `Protocol` in `src/engine/contracts/`.
- Implementations register under a stable string key (e.g., `risk_parity`, `ledoit_wolf`).
- Adding an implementation = new module file + one-line registry entry + isolated unit tests.
