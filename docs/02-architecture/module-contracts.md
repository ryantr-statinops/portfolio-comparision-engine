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
