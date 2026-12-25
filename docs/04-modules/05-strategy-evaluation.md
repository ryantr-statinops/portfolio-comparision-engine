# Module 05 — Strategy Evaluation

## Responsibility

Backtest portfolio strategies over historical data and compute performance/risk metrics for comparison.

## Contract (summary)

- Interface: `evaluate(strategy: StrategySpec, data, config) -> EvaluationResult`
- Output: equity curve, returns, drawdown, weights history, metrics, benchmark comparison.
- Full contract: [`../02-architecture/module-contracts.md`](../02-architecture/module-contracts.md#5-strategy-evaluation-contract).

## Sub-components

| Component | Role |
|---|---|
| Backtest engine | Rolling/periodic rebalance simulation |
| Cost model | Transaction cost / slippage application |
| Metrics calculator | Performance and risk metrics |
| Benchmark runner | Run baseline strategy for comparison |
| Report builder | Structured comparison output |

## Planned metrics

- Total Return, Annualized Return
- Volatility (annualized)
- Sharpe Ratio, Sortino Ratio
- Maximum Drawdown, Calmar Ratio
- VaR, CVaR

(Definitions in [`../05-experiments/metrics-catalog.md`](../05-experiments/metrics-catalog.md).)

## Configuration (example shape)

```yaml
backtest:
  start: 2020-01-01
  end: 2024-12-31
  rebalance_frequency: monthly   # daily|weekly|monthly|quarterly
  transaction_cost_bps: 10
  slippage_bps: 0
  benchmark:
    name: equal_weight
  initial_capital: 100000
```

## Edge cases / rules

- **No look-ahead:** weights for period `t` decided using data available <= decision time.
- **Rebalance calendar:** defined explicitly (e.g., first/last trading day of month).
- **Transaction costs:** applied on turnover (delta between target and current weights).
- **Missing prices during hold:** policy explicit (halt, mark-to-last, or fail).
- **Warm-up window:** estimation window before first rebalance must be defined.
- **Benchmark parity:** benchmark runs under the same calendar/cost rules when comparing.

## Out of scope

- Producing forecasts/covariances (Modules 02/03).
- Defining optimization logic (Module 04).
- Persisting experiment records (Module 06) — but outputs must be trackable.
