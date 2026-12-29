---
id: exp-spec
title: "Experiment Spec"
status: normative
phase: phase-1
target_src: src/engine/config/schema.py
depends_on:
  - docs/03-reference/module-contracts.md
---

# Experiment Spec

An experiment is defined by a declarative YAML specification validated by Pydantic (`src/engine/config/schema.py`) and resolved prior to execution.

## Canonical YAML Structure

```yaml
experiment:
  name: mvo-ledoitwolf-monthly
  description: "MVO with Ledoit-Wolf covariance, monthly rebalance"
  tags: {phase: mvp, universe: us-sample}
  seed: 42

data:
  source: {type: csv, path: data/raw/prices.csv}
  universe: {asset_ids: [AAPL, MSFT, GOOG, AMZN]}
  date_range: {start: "2018-01-01", end: "2024-12-31"}
  frequency: daily
  price_field: adj_close
  return_type: simple
  missing_policy: drop

components:
  return_estimator:
    name: historical_mean
    horizon: 21D              # top-level field
    params: {window: 252, annualize: true}
  covariance_estimator:
    name: ledoit_wolf
    allow_psd_projection: false
    params: {window: 252, annualize: true}
  tail_risk:                  # optional
    name: historical
    params: {confidence_levels: [0.95, 0.99]}
  optimizer:
    name: mean_variance
    strict: false
    params: {objective: max_sharpe, risk_free_rate: 0.0}
    constraints:
      long_only: true
      budget: 1.0
      max_weight: 0.25

strategy:
  warm_up_window: 252

backtest:
  start: "2020-01-01"
  end: "2024-12-31"
  rebalance_frequency: monthly
  transaction_cost_bps: 10
  slippage_bps: 0
  initial_capital: 100000
  benchmark: {name: equal_weight}  # optional, defaults to equal_weight

tracking:
  backend: local
  uri: ./runs
```

## Required vs Conditional Fields

- **Required:** `experiment.name`, `data`, `components.optimizer`, `backtest`. (`strategy.warm_up_window` defaults to `252`; `backtest.benchmark` defaults to `equal_weight`; `backtest.slippage_bps` defaults to `0`; `backtest.initial_capital` defaults to `100000`.)
- **Conditional:** `components.return_estimator` required iff `optimizer.requires_mu == True`; `components.covariance_estimator` required iff `optimizer.requires_cov == True`.

## Config Resolution Flow

```mermaid
flowchart LR
    UserYAML["User YAML"] --> Schema["Pydantic Validation<br/>(extra='forbid')"]
    Schema --> Cross["Cross-Field Checks<br/>(requires_mu / warm_up)"]
    Cross --> Resolve["Fill Defaults &<br/>Attach data_version"]
    Resolve --> Frozen["Frozen Resolved Config<br/>(persisted in RunRecord)"]
```

> [!IMPORTANT]
> Unknown YAML keys must fail validation immediately (`extra="forbid"`). Only the **frozen resolved config** is persisted to `RunRecord`, guaranteeing reproducibility.
