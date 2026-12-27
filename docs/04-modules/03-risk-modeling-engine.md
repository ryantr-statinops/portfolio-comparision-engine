---
id: mod-03-risk-modeling-engine
title: "Module 03 — Risk Modeling Engine"
status: normative
phase: phase-1
target_src: src/engine/risk/
target_tests: tests/risk/
depends_on:
  - docs/02-architecture/module-contracts.md
---

# Module 03 — Risk Modeling Engine

> [!NOTE]
> **Role:** Estimate volatility, covariance ($\Sigma$), correlation, and tail risk (VaR/CVaR).  
> **Target Package:** `src/engine/risk/` | **Test Suite:** `tests/risk/`

## 1. Scope & Boundaries

- **Owns:** Covariance estimators, volatility models, tail-risk estimators, near-PSD projection.
- **Does NOT own:** Return forecasting, portfolio optimization.

## 2. Target Package Layout (`src/engine/risk/`)

```text
src/engine/risk/
├── __init__.py
├── base.py              # PSD validation & near-PSD projection helpers
├── registry.py          # Covariance & tail-risk registries
├── sample.py            # Phase 1: Sample covariance
├── ledoit_wolf.py       # Phase 1–2: Ledoit-Wolf shrinkage covariance
├── ewma.py              # Phase 2: Exponentially weighted covariance
└── tail.py              # Phase 1–2: Historical & parametric VaR/CVaR
```

## 3. Public API & Contracts

```python
class CovarianceEstimatorProtocol(Protocol):
    name: str
    def estimate_covariance(
        self, returns: ReturnPanel, config: CovarianceEstimatorConfig
    ) -> CovarianceResult: ...
```

| Registry Key | Role | Phase |
|---|---|---|
| `sample` | Covariance | Phase 1 |
| `ledoit_wolf` | Covariance | Phase 1–2 |
| `ewma` | Volatility / Cov | Phase 2 |
| `garch` / `dcc_garch` | Volatility / Cov | Phase 2 |
| `historical` | Tail Risk (VaR/CVaR) | Phase 1 |
