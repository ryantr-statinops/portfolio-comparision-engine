# Experiment Spec

An experiment is a single, recorded run defined by a fully resolved configuration.

## Structure

```yaml
experiment:
  name: mvo-ledoitwolf-monthly
  description: "MVO with Ledoit-Wolf covariance, monthly rebalance"
  tags: {phase: mvp, universe: us-sample}
  seed: 42

data:
  source: {type: csv, path: data/raw/prices.csv}
  universe: {asset_ids: [AAPL, MSFT, GOOG, AMZN]}
  date_range: {start: 2018-01-01, end: 2024-12-31}
  frequency: daily
  price_field: adj_close
  return_type: simple
  missing_policy: drop

components:
  return_estimator:
    name: historical_mean
    params: {window: 252, annualize: true}
  covariance_estimator:
    name: ledoit_wolf
    params: {window: 252, annualize: true}
  optimizer:
    name: mean_variance
    params: {objective: max_sharpe, risk_free_rate: 0.0}
    constraints:
      long_only: true
      budget: 1.0
      max_weight: 0.25

backtest:
  start: 2020-01-01
  end: 2024-12-31
  rebalance_frequency: monthly
  transaction_cost_bps: 10
  benchmark: {name: equal_weight}

tracking:
  backend: local
  uri: ./runs
```

## Required fields

- `experiment.name`
- `data` (source + universe + range + frequency + return type)
- `components.optimizer` (name + constraints as applicable)
- `backtest` (range + rebalance + costs)

## Optional / conditional

- `components.return_estimator` — required if optimizer needs `mu` and no other `mu` source is provided.
- `components.covariance_estimator` — required if optimizer needs `Sigma`.
- `seed` — required for stochastic implementations.
- `tracking` — defaults to local.

## Resolved config

Before execution the runner produces a **resolved config**: defaults filled, params validated, component names resolved to implementations, data version attached. The resolved config is what gets recorded (not just the user shorthand).

## Naming / identity

- `run_id`: unique (e.g., UUID or timestamp+slug), assigned at execution.
- Runs with the same config but different data versions are different runs.
