---
id: mod-01-data-management
title: "Module 01 — Data Management"
status: normative
phase: phase-1
target_src: src/engine/data/
target_tests: tests/data/
depends_on:
  - docs/02-architecture/module-contracts.md
  - docs/03-data-contracts/market-data-schema.md
---

# Module 01 — Data Management

> [!NOTE]
> **Role:** Ingest market data, validate with Pandera, align calendars, compute returns, and persist versioned panels.  
> **Target Package:** `src/engine/data/` | **Test Suite:** `tests/data/`

## 1. Scope & Boundaries

- **Owns:** Ingestion adapters (CSV/Parquet/API), schema validation, missing-value & calendar alignment, return calculation, SHA-256 dataset manifests.
- **Does NOT own:** Return forecasting, covariance/risk math, optimization, backtesting.

## 2. Target Package Layout (`src/engine/data/`)

```text
src/engine/data/
├── __init__.py
├── registry.py          # Source loader registry (csv, parquet, api)
├── loaders.py           # CSVLoader, ParquetLoader, API adapters
├── validator.py         # Pandera PricePanel/ReturnPanel schemas & ValidationReport
├── preprocessor.py      # Calendar alignment & missing-value policies
├── returns.py           # Simple & log return builders
└── store.py             # Parquet + JSON manifest persistence
```

## 3. Architecture & Internal Flow

```mermaid
flowchart LR
    Raw["CSV / Parquet / API"] --> Loader["loaders.py"]
    Loader --> Validator["validator.py (Pandera)"]
    Validator --> Prep["preprocessor.py"]
    Prep --> Ret["returns.py"]
    Ret --> Store["store.py (Parquet + Manifest)"]
```

## 4. Public API & Contracts

```python
class DataManagementPipeline(Protocol):
    def load_and_prepare(
        self, source: DataSourceConfig, universe: UniverseSpec
    ) -> tuple[PricePanel, ReturnPanel, ValidationReport]: ...
```
