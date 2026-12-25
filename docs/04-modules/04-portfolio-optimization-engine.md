# Module 04 — Portfolio Optimization Engine

## Responsibility

Compute portfolio weights from expected returns, risk inputs, and constraints. This is the **core module**.

## Contract (summary)

- Interface: `optimize(inputs: OptimizationInput, config) -> OptimizationResult`
- Inputs: `asset_ids`, optional `mu`, optional `cov`, `constraints`, optional `current_weights`.
- Output: `weights`, solver status, expected portfolio return/risk, metadata.
- Full contract: [`../02-architecture/module-contracts.md`](../02-architecture/module-contracts.md#4-portfolio-optimization-engine-contract).

## Planned implementations

| Name (registry key) | Needs `mu` | Needs `cov` | Description |
|---|---:|---:|---|
| `mean_variance` | yes | yes | Max Sharpe / return-target / risk-aversion MVO |
| `min_variance` | no | yes | Minimum variance portfolio |
| `risk_parity` | no | yes | Equal risk contribution |
| `hrp` | no | yes (or corr) | Hierarchical Risk Parity |
| `black_litterman` | yes (views) | yes | Black-Litterman posterior + optimization |
| `cvar_optimization` | depends | depends | CVaR/expected-shortfall constrained optimization |

## Configuration (example shape)

```yaml
optimizer:
  name: mean_variance
  params:
    objective: max_sharpe        # max_sharpe | min_vol | target_return
    risk_free_rate: 0.0
  constraints:
    long_only: true
    budget: 1.0
    min_weight: 0.0
    max_weight: 0.25
```

## Edge cases / rules

- **Input validation:** optimizer declares required inputs; runner rejects missing inputs before solve.
- **Infeasible constraints:** return `solver_status=infeasible` with diagnostics; never return fabricated weights.
- **Numerical stability:** handle near-singular covariance (document regularization if applied).
- **Weight tolerance:** budget/bounds enforced within stated tolerance (e.g., 1e-6).
- **No hidden data access:** optimizer consumes only provided inputs/config.
- **Determinism:** same inputs + same config => same weights (for deterministic solvers).

## Out of scope

- Estimating `mu` or `Sigma` (Modules 02/03).
- Running the backtest loop (Module 05).
