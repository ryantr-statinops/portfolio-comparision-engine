---
id: mod-01-data-management
title: "Module 01 — Data Management"
status: normative
phase: phase-1
target_src: src/engine/data/
target_tests: tests/data/
depends_on:
  - docs/03-reference/module-contracts.md
  - docs/03-reference/data/market-data-schema.md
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

`DataManagementPipeline` is the module-level facade orchestrating `DataLoaderProtocol`, validator, preprocessor, returns builder, and store:

```python
class DataManagementPipeline(Protocol):
    def load_and_prepare(
        self, source: DataSourceConfig, universe: UniverseSpec
    ) -> tuple[PricePanel, ReturnPanel, ValidationReport]: ...
```

## 5. Mathematical Specification

$$
r_{i,t}^{\text{simple}} = \frac{P_{i,t}}{P_{i,t-1}} - 1, \qquad r_{i,t}^{\text{log}} = \ln\!\left(\frac{P_{i,t}}{P_{i,t-1}}\right)
$$

## 6. Invariants & Error Taxonomy

> [!WARNING]
> Missing-value handling (`drop`, `ffill` with limit, `raise`) must be explicit. Silent forward-fill is forbidden.

| Exception | Trigger |
|---|---|
| `DataIngestionError` | Missing file/columns, unreadable format, or price $\le 0$ |
| `ContractValidationError` | Duplicate `(date, asset_id)`, non-ascending index, or empty universe |

## 7. Configuration Schema

```yaml
data:
  source: {type: csv, path: data/raw/prices.csv}
  universe: {asset_ids: [AAPL, MSFT, GOOG]}
  date_range: {start: "2018-01-01", end: "2024-12-31"}
  frequency: daily
  price_field: adj_close
  return_type: simple
  missing_policy: drop
```

## 8. Acceptance & Verification Tests

- [ ] `test_loaders.py`: Loads synthetic CSV/Parquet into canonical `PricePanel`.
- [ ] `test_validator.py`: Rejects duplicate dates with `ContractValidationError` and non-positive prices with `DataIngestionError`.
- [ ] `test_returns.py`: Matches golden simple & log return values; `data_version` deterministic.
