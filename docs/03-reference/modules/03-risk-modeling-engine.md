---
id: mod-03-risk-modeling-engine
title: "Module 03 — Risk Modeling Engine"
status: normative
phase: phase-1
target_src: src/engine/risk/
target_tests: tests/risk/
depends_on:
  - docs/03-reference/module-contracts.md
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

class TailRiskEstimatorProtocol(Protocol):
    name: str
    def estimate_tail_risk(
        self, returns: ReturnPanel | pd.Series, config: TailRiskConfig
    ) -> TailRiskResult: ...
```

| Registry Key | Role | Phase |
|---|---|---|
| `sample` | Covariance | Phase 1 |
| `ledoit_wolf` | Covariance | Phase 1–2 |
| `ewma` | Volatility / Cov | Phase 2 |
| `garch` / `dcc_garch` | Volatility / Cov | Phase 2 |
| `lstm_vol` | Volatility | Phase 2 |
| `historical` | Tail Risk (VaR/CVaR) | Phase 1 |

## 4. Mathematical Specification

**Sample Covariance** (over window $W$, annualized by $N$):
$$
\hat{\Sigma} = \frac{1}{W - 1} (R - \bar{R})^\top (R - \bar{R}), \qquad \hat{\Sigma}_{\text{ann}} = \hat{\Sigma} \cdot N
$$

**Ledoit-Wolf Shrinkage** toward structured target $F$:
$$
\hat{\Sigma}_{\text{LW}} = (1 - \delta)\hat{\Sigma} + \delta F, \qquad \delta \in [0, 1]
$$

**Historical VaR & CVaR** at confidence $\alpha \in (0, 1)$ (loss $L = -r$):
$$
\text{VaR}_\alpha = \inf\{x : P(L \le x) \ge \alpha\}, \qquad \text{CVaR}_\alpha = \mathbb{E}[L \mid L \ge \text{VaR}_\alpha]
$$

## 5. Invariants & Error Taxonomy

> [!IMPORTANT]
> **Symmetry & PSD:** $\Sigma$ must be symmetric ($\Sigma = \Sigma^\top$) and positive semi-definite ($\lambda_{\min}(\Sigma) \ge -\epsilon$). Any near-PSD projection must set `metadata["psd_adjusted"] = True`.

| Exception | Trigger |
|---|---|
| `InsufficientHistoryError` | `len(returns) < window` or `< 2` observations |
| `ContractValidationError` | `NaN`/`inf` in returns or non-PSD matrix when `allow_psd_projection=False` |

## 6. Configuration Schema

```yaml
covariance_estimator:
  name: ledoit_wolf
  allow_psd_projection: false
  params: {window: 252, annualize: true}

tail_risk:
  name: historical
  params: {confidence_levels: [0.95, 0.99]}
```

## 7. Acceptance & Verification Tests

- [ ] `test_covariance.py`: Verifies symmetry, PSD eigenvalues, and annualization scaling.
- [ ] `test_psd.py`: Verifies near-PSD projection sets `metadata["psd_adjusted"] = True`.
- [ ] `test_tail.py`: Verifies $\text{CVaR}_\alpha \ge \text{VaR}_\alpha$ on synthetic return distributions.
