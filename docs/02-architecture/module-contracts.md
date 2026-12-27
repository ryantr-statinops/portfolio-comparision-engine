---
id: arch-module-contracts
title: "Module Contracts (Normative)"
status: normative
phase: phase-1
target_src: src/engine/contracts/
depends_on:
  - docs/01-overview/design-principles.md
  - docs/03-data-contracts/market-data-schema.md
---

# Module Contracts

> [!IMPORTANT]
> This document defines the **normative Python contracts** (`src/engine/contracts/`) that make all implementations interchangeable.

## Contract Overview

```mermaid
classDiagram
    class PricePanel {
        +DataFrame prices
        +str frequency
        +str data_version
    }
    class ReturnPanel {
        +DataFrame returns
        +str return_type
        +str frequency
        +str data_version
    }
    class ExpectedReturnResult {
        +list~str~ asset_ids
        +Series mu
        +str horizon
        +dict metadata
    }
    class CovarianceResult {
        +list~str~ asset_ids
        +DataFrame cov
        +bool annualized
        +dict metadata
    }
    class OptimizationInput {
        +list~str~ asset_ids
        +Series mu
        +DataFrame cov
        +OptimizationConstraints constraints
    }
    class OptimizationResult {
        +list~str~ asset_ids
        +Series weights
        +str solver_status
        +dict metadata
    }
    PricePanel --> ReturnPanel : derives
    ReturnPanel --> ExpectedReturnResult : 02 Forecasting
    ReturnPanel --> CovarianceResult : 03 Risk
    ExpectedReturnResult --> OptimizationInput
    CovarianceResult --> OptimizationInput
    OptimizationInput --> OptimizationResult : 04 Optimizer
```

## General Conventions

- **Identifiers:** `asset_id` is a non-empty `str` unique within a dataset.
- **Time index:** `date` is UTC-normalized, sorted ascending, with no duplicates.
- **Alignment:** All vectors/matrices entering `04` must share identical `asset_ids` ordering.
- **No side effects:** Compute modules (`02`–`05`) never write files or mutate global state.
- **Metadata:** Every result carries `method`, `params` (resolved), and `generated_at` (UTC ISO-8601).

---

## 1. Data Management Contract (`src/engine/contracts/data.py`)

```python
class DataLoaderProtocol(Protocol):
    name: str
    def load(self, source: DataSourceConfig, universe: UniverseSpec) -> tuple[PricePanel, ReturnPanel, ValidationReport]: ...
```

- **Outputs:**
  - `PricePanel`: `prices: pd.DataFrame` (index=`date`, cols=`asset_ids`, values > 0), `frequency`, `currency`, `data_version`.
  - `ReturnPanel`: `returns: pd.DataFrame` aligned to `PricePanel`, `return_type: Literal["simple", "log"]`, `frequency`, `data_version`.
  - `ValidationReport`: `passed: bool`, `issues: list[ValidationIssue]`.
- **Invariants:** No duplicate `(date, asset_id)`, dates strictly ascending, finite prices `> 0`.

---

## 2. Forecasting Engine Contract (`src/engine/contracts/estimators.py`)

```python
class ReturnEstimatorProtocol(Protocol):
    name: str
    def estimate_returns(self, returns: ReturnPanel, config: ReturnEstimatorConfig) -> ExpectedReturnResult: ...
```

- **Config:** `ReturnEstimatorConfig(name: str, horizon: str, params: dict[str, Any])` — `horizon` is top-level (e.g., `"21D"`).
- **Output (`ExpectedReturnResult`):** `asset_ids`, `mu` (`asset_id -> float`), `horizon`, optional `confidence`, `metadata`.
- **Invariants:** `mu` matches requested `asset_ids` (or declares dropped assets explicitly); no `NaN`/`inf`.

---

## 3. Risk Modeling Engine Contract (`src/engine/contracts/estimators.py`)

```python
class CovarianceEstimatorProtocol(Protocol):
    name: str
    def estimate_covariance(self, returns: ReturnPanel, config: CovarianceEstimatorConfig) -> CovarianceResult: ...

class TailRiskEstimatorProtocol(Protocol):
    name: str
    def estimate_tail_risk(self, returns: ReturnPanel | pd.Series, config: TailRiskConfig) -> TailRiskResult: ...
```

- **Covariance Output (`CovarianceResult`):** `asset_ids`, `cov` ($N \times N$ matrix), optional `volatility`, optional `correlation`, `frequency`, `annualized: bool`, `metadata`.
- **Invariants:** $\Sigma$ is symmetric and positive semi-definite (PSD); if near-PSD projection is applied, `metadata["psd_adjusted"] = True`. No `NaN`/`inf`.
