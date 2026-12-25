# Configuration

Configuration drives component selection and parameters. No algorithm or dataset is hardcoded.

## Principles

- Config selects **which** implementation runs; code defines **how**.
- Configs are explicit, versionable (YAML/TOML/JSON), and recorded in experiment runs.
- Unknown keys should fail validation (avoid silent typos).
- Defaults exist but are serialized into the resolved config.

## Main config areas

### 1. Data config
- source (type/path/provider), universe, date range, frequency
- price field, return type, missing-value policy
- See: `03-data-contracts/market-data-schema.md`

### 2. Component config
Each module role is selected by `name` + `params`:

```yaml
return_estimator: {name: historical_mean, params: {window: 252}}
covariance_estimator: {name: ledoit_wolf, params: {window: 252}}
optimizer: {name: risk_parity, params: {}, constraints: {long_only: true, budget: 1.0}}
```

### 3. Backtest config
- start/end, rebalance frequency, transaction_cost_bps, slippage_bps
- benchmark selection, initial capital

### 4. Experiment/tracking config
- experiment name/tags/seed
- tracking backend (`local` / `mlflow`) and URI

## Experiment spec

The full run configuration is the **experiment spec**. See [`../05-experiments/experiment-spec.md`](../05-experiments/experiment-spec.md).

## Validation

- Schema-validate configs before execution (pydantic or equivalent).
- Validate cross-field constraints (e.g., optimizer requires `cov` => covariance_estimator must be set).
- Resolve and freeze config before run; store the resolved form.

## Secrets

- API keys/credentials are injected via environment variables, not stored in config files or run records.
- Config references env var names (e.g., `${DATA_API_KEY}`) where needed.
