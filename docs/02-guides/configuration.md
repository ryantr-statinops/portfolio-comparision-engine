---
id: guide-configuration
title: "Configuration Guide"
status: normative
phase: phase-1
target_src: src/engine/config/
depends_on:
  - docs/05-experiments/experiment-spec.md
---

# Configuration

Configuration drives component selection and parameters in `src/engine/`. No algorithm or dataset is hardcoded.

## Principles

- Unknown keys fail Pydantic validation (`extra="forbid"`).
- Defaults are explicitly serialized into the **resolved config** before execution.
- Cross-field constraints (e.g., `optimizer.requires_mu` $\implies$ `return_estimator` required) are validated before any compute runs.

## Component Wiring Example

```yaml
components:
  return_estimator:
    name: historical_mean
    horizon: 21D            # top-level field
    params: {window: 252, annualize: true}
  covariance_estimator:
    name: ledoit_wolf
    params: {window: 252, annualize: true}
  optimizer:
    name: risk_parity
    params: {}
    constraints: {long_only: true, budget: 1.0}
```

## Secrets

> [!WARNING]
> Never store API keys or credentials in YAML configs or `RunRecord`s. Reference environment variables (e.g., `${DATA_API_KEY}`) and keep `.env` gitignored.

See [`experiment-spec.md`](../05-experiments/experiment-spec.md) for the complete YAML schema.
