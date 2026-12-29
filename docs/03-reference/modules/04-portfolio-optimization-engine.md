---
id: mod-04-portfolio-optimization
title: "Module 04 — Portfolio Optimization Engine"
status: normative
phase: phase-1
target_src: src/engine/optimization/
target_tests: tests/optimization/
depends_on:
  - docs/03-reference/module-contracts.md
---

# Module 04 — Portfolio Optimization Engine

> [!NOTE]
> **Role:** Compute optimal portfolio weights $w$ from $\mu$, $\Sigma$, and composable constraints. **Core module.**  
> **Target Package:** `src/engine/optimization/` | **Test Suite:** `tests/optimization/`

## 1. Scope & Boundaries

- **Owns:** Optimization solvers (`mean_variance`, `min_variance`, `risk_parity` in Phase 1; `hrp`, `black_litterman`, `cvar_optimization` in Phase 2), constraint validation, solver status reporting.
- **Does NOT own:** Estimating $\mu$ or $\Sigma$ (`02`/`03`), running the backtest loop (`05`).

## 2. Target Package Layout (`src/engine/optimization/`)

```text
src/engine/optimization/
├── __init__.py
├── base.py              # Input validator (requires_mu / requires_cov) & tolerance checks
├── mean_variance.py     # Phase 1: MVO (max_sharpe, min_vol, target_return)
├── min_variance.py      # Phase 1: Global minimum variance
├── risk_parity.py       # Phase 1: Equal risk contribution
└── advanced/            # Phase 2+: hrp.py, black_litterman.py, cvar.py
```

## 3. Public API & Contracts

```python
class OptimizerProtocol(Protocol):
    name: str
    requires_mu: bool
    requires_cov: bool
    def optimize(
        self, inputs: OptimizationInput, config: OptimizerConfig
    ) -> OptimizationResult: ...
```

| Registry Key | `requires_mu` | `requires_cov` | Phase |
|---|:---:|:---:|---|
| `mean_variance` | yes | yes | Phase 1 |
| `min_variance` | no | yes | Phase 1 |
| `risk_parity` | no | yes | Phase 1 |
| `hrp` | no | yes | Phase 2 |
| `black_litterman` | `bool` (true if views provided) | yes | Phase 2 |
| `cvar_optimization` | `bool` (true if target return set) | `bool` (optional) | Phase 2 |

> [!NOTE]
> `requires_mu` and `requires_cov` are boolean properties (`bool`), resolved dynamically from config for hybrid optimizers (`black_litterman`, `cvar_optimization`).

## 4. Mathematical Formulations

**Minimum Variance (`min_variance`):**
$$
\min_{w} \quad w^\top \Sigma w \qquad \text{s.t.} \quad \mathbf{1}^\top w = \text{budget}, \quad w_{\min} \le w \le w_{\max}
$$

**Mean-Variance (`mean_variance`, Max Sharpe via Cornuejols–Tütüncü):**
Non-convex Sharpe maximization is homogenized into a convex QP with $y = \kappa w$, $\kappa > 0$:
$$
\min_{y \ge 0, \kappa > 0} \quad y^\top \Sigma y \qquad \text{s.t.} \quad (\mu - r_f)^\top y = 1, \quad \mathbf{1}^\top y = \kappa \cdot \text{budget}, \quad \kappa w_{\min} \le y \le \kappa w_{\max}
$$
Recover $w^* = y^* / \kappa^*$. (`min_vol` minimizes $w^\top \Sigma w$; `target_return` adds $\mu^\top w \ge \mu_{\text{target}}$.)

**Risk Parity (`risk_parity`, Equal Risk Contribution):**
$$
\min_{w \ge \epsilon} \sum_{i=1}^{N} \sum_{j=1}^{N} \left( w_i (\Sigma w)_i - w_j (\Sigma w)_j \right)^2 \qquad \text{s.t.} \quad \mathbf{1}^\top w = \text{budget}, \quad w_{\min} \le w \le w_{\max}
$$
($\epsilon > 0$ ensures a closed feasible domain; optional `min_weight` / `max_weight` bounds apply when configured.)

## 5. Invariants & Error Taxonomy

> [!IMPORTANT]
> **Infeasible Problems:** Never fabricate fallback weights. Return `solver_status="infeasible"` with diagnostics (or raise `InfeasibleOptimizationError` if `strict=True`).

- Budget tolerance: $|\sum_i w_i - \text{budget}| \le 10^{-6}$.
- Missing required `mu` or `cov` raises `ContractValidationError` before solver invocation.

## 6. Configuration Schema

```yaml
optimizer:
  name: mean_variance
  strict: false
  params: {objective: max_sharpe, risk_free_rate: 0.0}
  constraints: {long_only: true, budget: 1.0, min_weight: 0.0, max_weight: 0.25}
```

## 7. Acceptance & Verification Tests

- [ ] `test_mvo.py`, `test_min_var.py`, `test_risk_parity.py`: Verify KKT/ERC optimality on 3-asset synthetic PSD covariance.
- [ ] `test_infeasible.py`: Verifies `max_weight=0.1` on 4 assets ($\sum w_i = 1$) returns `solver_status="infeasible"`.
