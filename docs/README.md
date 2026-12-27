---
id: docs-index
title: "PortfolioLab Documentation Hub"
status: normative
phase: phase-1
target_src: src/engine/
---

# PortfolioLab Documentation

**PortfolioLab** is a modular, extensible, and reproducible quantitative portfolio research engine (Python library + CLI, notebook-friendly). This `docs/` directory is the **single source of truth** for architecture, normative contracts, mathematical definitions, and `src/engine/` specifications.

> [!IMPORTANT]
> **Contracts are normative:** If `src/engine/` and `docs/` disagree, update the contract first (via an ADR when breaking), then update the implementation and tests.

---

## Navigation by Diátaxis

| Category | Purpose | Documents |
|---|---|---|
| **Tutorials** | Learning-oriented setup & first run | [Getting Started](06-guides/getting-started.md) |
| **How-to Guides** | Task-oriented recipes & extension | [Configuration](06-guides/configuration.md), [Extension Guide](02-architecture/extension-guide.md), [Development Guide](06-guides/development-guide.md) |
| **Explanation** | Why the system is designed this way | [Vision & Scope](01-overview/vision-and-scope.md), [Design Principles](01-overview/design-principles.md), [System Architecture](02-architecture/system-architecture.md), [Data Flow](02-architecture/data-flow.md), [Reproducibility](05-experiments/reproducibility.md), [ADRs](07-decisions/README.md) |
| **Reference** | Normative contracts, schemas & math | [Module Contracts](02-architecture/module-contracts.md), [Traceability Matrix](02-architecture/traceability-matrix.md), [Market Data Schema](03-data-contracts/market-data-schema.md), [Dataset Versioning](03-data-contracts/dataset-versioning.md), [Module Specs (01–06)](#module-specifications-04-modules), [Experiment Spec](05-experiments/experiment-spec.md), [Metrics Catalog](05-experiments/metrics-catalog.md), [Glossary](01-overview/glossary.md) |

---

## Reading Paths by Role

### 1. Quant Researcher (Using the Engine)
1. [Vision & Scope](01-overview/vision-and-scope.md) — what PortfolioLab does and does not do.
2. [Getting Started](06-guides/getting-started.md) & [Configuration](06-guides/configuration.md) — how to configure and run experiments.
3. [Experiment Spec](05-experiments/experiment-spec.md) & [Metrics Catalog](05-experiments/metrics-catalog.md) — YAML structure and exact metric formulas.

### 2. Module Contributor (Adding an Estimator / Optimizer)
1. [Design Principles](01-overview/design-principles.md) — modularity and zero-hardcoding rules.
2. [Module Contracts](02-architecture/module-contracts.md) — Python `Protocol`s, DTOs, invariants, and error taxonomy.
3. [Extension Guide](02-architecture/extension-guide.md) — step-by-step checklist to implement, register, and test.
4. Target spec in `04-modules/` + [Development Guide](06-guides/development-guide.md).

### 3. Core Maintainer (Architecture & Implementation)
1. [System Architecture](02-architecture/system-architecture.md) & [Data Flow](02-architecture/data-flow.md) — C4 views and dependency boundaries.
2. [Traceability Matrix](02-architecture/traceability-matrix.md) — 1-to-1 mapping from specs to `src/engine/` and `tests/`.
3. [ADRs](07-decisions/README.md) & [Roadmap](08-roadmap/roadmap.md) — recorded architectural decisions and phased delivery.

---

## Module Specifications (`04-modules/`)

| Module | Package (`src/engine/`) | Spec |
|---|---|---|
| 01. Data Management | `src/engine/data/` | [01-data-management.md](04-modules/01-data-management.md) |
| 02. Forecasting Engine | `src/engine/forecasting/` | [02-forecasting-engine.md](04-modules/02-forecasting-engine.md) |
| 03. Risk Modeling Engine | `src/engine/risk/` | [04-modules/03-risk-modeling-engine.md](04-modules/03-risk-modeling-engine.md) |
| 04. Portfolio Optimization | `src/engine/optimization/` | [04-modules/04-portfolio-optimization-engine.md](04-modules/04-portfolio-optimization-engine.md) |
| 05. Strategy Evaluation | `src/engine/evaluation/` | [04-modules/05-strategy-evaluation.md](04-modules/05-strategy-evaluation.md) |
| 06. Experiment Management | `src/engine/experiments/` | [04-modules/06-experiment-management.md](04-modules/06-experiment-management.md) |

---

## Documentation Status Matrix

| Area | Files | Status |
|---|---|---|
| Overview | [vision-and-scope.md](01-overview/vision-and-scope.md), [design-principles.md](01-overview/design-principles.md), [glossary.md](01-overview/glossary.md) | Normative |
| Architecture & Contracts | [system-architecture.md](02-architecture/system-architecture.md), [data-flow.md](02-architecture/data-flow.md), [module-contracts.md](02-architecture/module-contracts.md), [traceability-matrix.md](02-architecture/traceability-matrix.md) | Normative |
| Data Contracts | [market-data-schema.md](03-data-contracts/market-data-schema.md), [dataset-versioning.md](03-data-contracts/dataset-versioning.md) | Normative |
| Module Specs | `docs/04-modules/01–06` | Normative (Phase 1) |
| Experiments & Metrics | [experiment-spec.md](05-experiments/experiment-spec.md), [metrics-catalog.md](05-experiments/metrics-catalog.md), [reproducibility.md](05-experiments/reproducibility.md) | Normative |
| Decisions & Roadmap | [ADRs](07-decisions/README.md), [roadmap.md](08-roadmap/roadmap.md) | Active |

## Conventions

- Language: English (technical specs); see [_templates/README.md](_templates/README.md) for YAML frontmatter, KaTeX math, Mermaid, and Alert standards.
- Dates use ISO-8601 (`YYYY-MM-DD`); timestamps use UTC ISO-8601 unless stated otherwise.
- No hardcoded tickers, datasets, providers, models, or optimizers inside `src/engine/`.
