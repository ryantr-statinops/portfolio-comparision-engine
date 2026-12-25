# Metrics Catalog

Canonical definitions for evaluation metrics. Implementations must follow these conventions.

## Conventions

- **Returns** are periodic (per bar) unless stated.
- **Annualization factor** `N` derives from declared frequency: daily=252, weekly=52, monthly=12 (configurable; must be recorded).
- **Risk-free rate** `rf` is annualized when provided; convert to per-period for per-period ratios as needed. Default `rf = 0`.
- Report metrics as decimals (0.10 = 10%) unless a report layer formats as percent.

## Performance

| Metric | Definition |
|---|---|
| **Total Return** | `(V_end / V_start) - 1` over the backtest period |
| **Annualized Return** | `(1 + Total Return)^(N / T) - 1`, where `T` = number of periods |
| **Cumulative Return** | Equity curve normalized to 1.0 at start: `V_t / V_start` |

## Risk

| Metric | Definition |
|---|---|
| **Volatility (ann.)** | `std(r_p) * sqrt(N)` over portfolio returns |
| **Downside Deviation** | `sqrt(mean(min(r_p - mar, 0)^2)) * sqrt(N)` (MAR default 0) |
| **Maximum Drawdown** | `min_t( (V_t - peak_t) / peak_t )` (negative value) |
| **VaR (alpha)** | Loss threshold at confidence `alpha` (e.g., 95%) per configured method (historical/parametric) |
| **CVaR / ES (alpha)** | Expected loss given loss exceeds VaR at `alpha` |

## Risk-adjusted

| Metric | Definition |
|---|---|
| **Sharpe Ratio** | `(ann_return - rf) / ann_volatility` |
| **Sortino Ratio** | `(ann_return - rf) / downside_deviation` |
| **Calmar Ratio** | `ann_return / abs(max_drawdown)` |

## Portfolio / turnover

| Metric | Definition |
|---|---|
| **Turnover** | Sum of absolute weight changes at rebalance (per event or annualized, declared) |
| **Transaction Cost** | `turnover * cost_bps / 10000` applied per rebalance |

## Comparison rules

- Compare strategies on identical: universe, date range, frequency, cost model, rebalance calendar.
- Report both absolute metrics and delta vs benchmark.
- When a metric is undefined (e.g., zero volatility, zero drawdown), return `null`/`NaN` with a reason — do not coerce to 0.
