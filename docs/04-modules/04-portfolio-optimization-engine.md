---
id: mod-04-portfolio-optimization
title: "Module 04 — Portfolio Optimization Engine"
status: normative
phase: phase-1
target_src: src/engine/optimization/
target_tests: tests/optimization/
depends_on:
  - docs/02-architecture/module-contracts.md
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
├── registry.py          # Name-to-optimizer registry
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
| `black_litterman` | views | yes | Phase 2 |
| `cvar_optimization` | depends | depends | Phase 2 |
