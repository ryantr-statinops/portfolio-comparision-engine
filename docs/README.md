# PortfolioLab Documentation

PortfolioLab is a modular, extensible, and reproducible quantitative portfolio research engine for strategy comparison (Python library + CLI, notebook-friendly).

This `docs/` directory is the source of truth for product scope, architecture, data contracts, module interfaces, and experiment/reproducibility rules. Code should conform to the contracts defined here.

## How to read

1. **Start here (context and rules)**
   - [`01-overview/vision-and-scope.md`](01-overview/vision-and-scope.md) — what PortfolioLab is and is not.
   - [`01-overview/design-principles.md`](01-overview/design-principles.md) — the four non-negotiable design principles.
   - [`01-overview/glossary.md`](01-overview/glossary.md) — canonical terminology.

2. **Understand the system**
   - [`02-architecture/system-architecture.md`](02-architecture/system-architecture.md) — module boundaries and dependency rules.
   - [`02-architecture/data-flow.md`](02-architecture/data-flow.md) — end-to-end workflow and optional stages.
   - [`02-architecture/module-contracts.md`](02-architecture/module-contracts.md) — **core** input/output contracts that make modules interchangeable.
   - [`02-architecture/extension-guide.md`](02-architecture/extension-guide.md) — how to add a new implementation without changing other modules.

3. **Data & experiments**
   - [`03-data-contracts/market-data-schema.md`](03-data-contracts/market-data-schema.md) — canonical market data / returns schema.
   - [`03-data-contracts/dataset-versioning.md`](03-data-contracts/dataset-versioning.md) — data versioning and lineage.
   - [`05-experiments/experiment-spec.md`](05-experiments/experiment-spec.md) — experiment configuration structure.
   - [`05-experiments/reproducibility.md`](05-experiments/reproducibility.md) — what must be captured to reproduce a result.
   - [`05-experiments/metrics-catalog.md`](05-experiments/metrics-catalog.md) — metric definitions and conventions.

4. **Module details** (`04-modules/`)
   - One file per module: responsibility, contract, planned implementations, configuration, edge cases.

5. **Working in the repo**
   - [`06-guides/getting-started.md`](06-guides/getting-started.md), [`configuration.md`](06-guides/configuration.md), [`development-guide.md`](06-guides/development-guide.md).
   - [`07-decisions/`](07-decisions/README.md) — Architecture Decision Records (ADRs).
   - [`08-roadmap/roadmap.md`](08-roadmap/roadmap.md) — phased delivery plan.

## Conventions

- Language: English.
- Contracts are normative: if code and docs disagree, update the contract (via ADR when breaking) then the code.
- Every new implementation must declare which contract it satisfies and be runnable in isolation given a valid input.
- No hardcoded tickers, datasets, providers, models, or optimizers inside module logic; selection happens via configuration/registry.
- Dates use ISO-8601 (`YYYY-MM-DD`); timestamps use UTC ISO-8601 unless stated otherwise.
