---
id: mod-05-strategy-evaluation
title: "Module 05 — Strategy Evaluation"
status: normative
phase: phase-1
target_src: src/engine/evaluation/
target_tests: tests/evaluation/
depends_on:
  - docs/03-reference/module-contracts.md
  - docs/03-reference/metrics-catalog.md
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
└── report.py            # Phase 1: basic comparison DataFrame; Phase 3: full Markdown/reporting suite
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
        BT->>Cost: Apply (cost_bps + slippage_bps) / 1e4 * sum(|w_target - w_drifted|)
    end
```

## 4. Mathematical Specification

At rebalance date $t$, let $w_t^-$ be pre-rebalance drifted weights and $w_t^+$ be target weights:
$$
\tau_t = \sum_{i=1}^{N} \left|w_{i,t}^+ - w_{i,t}^-\right|, \qquad \text{Cost}_t = \tau_t \cdot \frac{\text{cost\_bps} + \text{slippage\_bps}}{10{,}000}
$$

Net portfolio return earned over $(t, t+1]$ by weights set at $t$ (no look-ahead):
$$
R_{p,t+1} = \left(\sum_{i=1}^{N} w_{i,t}^+ r_{i,t+1}\right) - \text{Cost}_t
$$

## 5. Invariants & Error Taxonomy

> [!WARNING]
> **Warm-up & No Look-Ahead:** Data prior to `backtest.start` must cover at least `strategy.warm_up_window` observations, otherwise raise `InsufficientHistoryError`. Benchmark runs on identical calendar and cost rules.

## 6. Configuration Schema

```yaml
strategy:
  warm_up_window: 252

backtest:
  start: "2020-01-01"
  end: "2024-12-31"
  rebalance_frequency: monthly
  transaction_cost_bps: 10
  slippage_bps: 0
  benchmark: {name: equal_weight}
  initial_capital: 100000
```

## 7. Acceptance & Verification Tests

- [ ] `test_no_lookahead.py`: Perturbing future prices $t > t_0$ leaves weights at $t_0$ bit-for-bit identical.
- [ ] `test_backtest.py`: Verifies turnover cost deduction and `warm_up_window` guard.
- [ ] `test_metrics_golden.py`: Matches golden Sharpe, Sortino, Max Drawdown, Calmar on fixture series.
