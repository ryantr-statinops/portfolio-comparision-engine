---
id: mod-05-strategy-evaluation
title: "Module 05 — Strategy Evaluation"
status: normative
phase: phase-1
target_src: src/engine/evaluation/
target_tests: tests/evaluation/
depends_on:
  - docs/02-architecture/module-contracts.md
  - docs/05-experiments/metrics-catalog.md
---

# Module 05 — Strategy Evaluation

> [!NOTE]
> **Role:** Simulate portfolio strategies over historical panels without look-ahead and compute metrics.  
> **Target Package:** `src/engine/evaluation/` | **Test Suite:** `tests/evaluation/`

## 1. Scope & Boundaries

- **Owns:** Rolling/periodic rebalance simulation, turnover & transaction cost model, metrics calculation, benchmark execution, comparison reports.
- **Does NOT own:** Forecasting/risk estimation (`02`/`03`), optimization math (`04`), run persistence (`06`).

## 2. Target Package Layout (`src/engine/evaluation/`)

```text
src/engine/evaluation/
├── __init__.py
├── backtest.py          # Rebalance loop & strict <= t slicing
├── costs.py             # Turnover & bps cost/slippage model
├── metrics.py           # Canonical metrics implementation
├── benchmark.py         # Equal-weight / buy-and-hold benchmark runner
└── report.py            # Side-by-side comparison DataFrame/Markdown builder
```

## 3. Backtest Rebalance Sequence

```mermaid
sequenceDiagram
    participant BT as backtest.py
    participant Est as Estimators (02/03)
    participant Opt as Optimizer (04)
    participant Cost as costs.py

    BT->>BT: Validate warm_up_window <= idx(backtest.start)
    loop Each rebalance date t
        BT->>Est: Pass ReturnPanel.loc[:t]
        Est-->>BT: mu_t, Sigma_t
        BT->>Opt: optimize(mu_t, Sigma_t, w_prev)
        Opt-->>BT: w_target
        BT->>Cost: Apply turnover_bps * sum(|w_target - w_drifted|)
    end
```
