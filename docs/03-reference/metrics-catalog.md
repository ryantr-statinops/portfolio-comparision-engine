---
id: exp-metrics-catalog
title: "Metrics Catalog"
status: normative
phase: phase-1
target_src: src/engine/evaluation/metrics.py
depends_on:
  - docs/03-reference/data/market-data-schema.md
---

# Metrics Catalog

Canonical mathematical definitions for all evaluation metrics in `src/engine/evaluation/metrics.py`.

## Conventions

- Let $r_t$ be periodic portfolio returns for $t = 1, \dots, T$, and $V_t$ be the equity curve ($V_0 = 1$ normalized).
- Annualization factor $P \in \{252, 52, 12\}$ derives from `frequency` ($N$ denotes asset count).
- Risk-free rate $r_f$ is annualized (default $r_f = 0$). Metrics are reported as decimals (`0.10` = `10%`).

## 1. Performance Metrics

$$
\text{Total Return} = \frac{V_T}{V_0} - 1
$$

$$
\text{Annualized Return} = \left(\frac{V_T}{V_0}\right)^{P / T} - 1
$$

## 2. Risk Metrics

**Annualized Volatility & Downside Deviation** (sample `ddof=1` for $\sigma_{\text{ann}}$; population $1/T$ for $\sigma_{\text{down}}$ with Minimum Acceptable Return $\text{MAR} = 0$):
$$
\sigma_{\text{ann}} = \text{std}(r, \text{ddof}=1) \cdot \sqrt{P}, \qquad \sigma_{\text{down}} = \sqrt{\frac{1}{T}\sum_{t=1}^{T} \min(r_t - \text{MAR}, 0)^2} \cdot \sqrt{P}
$$

**Maximum Drawdown** (non-positive):
$$
\text{MDD} = \min_{t \in [0, T]} \left(\frac{V_t - \max_{s \le t} V_s}{\max_{s \le t} V_s}\right)
$$

**Value at Risk & Conditional VaR** at confidence $\alpha$ (on loss $L_t = -r_t$):
$$
\text{VaR}_\alpha = \inf\{x : P(L \le x) \ge \alpha\}, \qquad \text{CVaR}_\alpha = \mathbb{E}[L \mid L \ge \text{VaR}_\alpha]
$$

## 3. Risk-Adjusted Ratios

$$
\text{Sharpe} = \frac{R_{\text{ann}} - r_f}{\sigma_{\text{ann}}}, \qquad \text{Sortino} = \frac{R_{\text{ann}} - r_f}{\sigma_{\text{down}}}, \qquad \text{Calmar} = \frac{R_{\text{ann}}}{|\text{MDD}|}
$$

> [!NOTE]
> PortfolioLab uses geometric annualized return ($R_{\text{ann}}$, CAGR) in the Sharpe, Sortino, and Calmar numerators rather than arithmetic mean excess return.

## 4. Portfolio Turnover & Transaction Cost

At rebalance $t$ with drifted weights $w_t^-$ and target weights $w_t^+$:
$$
\tau_t = \sum_{i=1}^{N} |w_{i,t}^+ - w_{i,t}^-|, \qquad \text{Cost}_t = \tau_t \cdot \frac{\text{cost\_bps}}{10{,}000}
$$

## 5. Edge-Case & Comparison Rules

> [!IMPORTANT]
> When $T = 0$, $V_0 \le 0$, or a denominator is zero ($\sigma_{\text{ann}} = 0$, $\sigma_{\text{down}} = 0$, or $\text{MDD} = 0$), return `NaN`/`None` with an explicit reason — **never coerce undefined metrics or ratios to `0.0`**.

- Compare strategies only under identical `universe`, `date_range`, `frequency`, `rebalance_frequency`, and `cost` model.
