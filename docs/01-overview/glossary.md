---
id: overview-glossary
title: "Glossary"
status: normative
phase: phase-1
target_src: src/engine/contracts/
---

# Glossary

Canonical terms and mathematical symbols used across PortfolioLab `docs/` and `src/engine/`.

| Term | Symbol | Definition |
|---|---|---|
| **Asset** | $i \in \{1, \dots, N\}$ | Tradable instrument identified by a stable `asset_id` string within a dataset. |
| **Universe** | $\mathcal{U}$ | Ordered list of `asset_id`s eligible for an experiment or optimization run. |
| **Price** | $P_{i,t}$ | Market price series per asset. Default convention: adjusted close (`adj_close > 0`). |
| **Return** | $r_{i,t}$ | Period return of asset $i$ ending at $t$. Default: simple return; log return allowed via config.[^return-def] |
| **Expected Return** | $\mu \in \mathbb{R}^N$ | Forecasted/estimated mean return vector per asset over a defined horizon. |
| **Covariance Matrix** | $\Sigma \in \mathbb{R}^{N \times N}$ | Symmetric positive semi-definite (PSD) asset-by-asset covariance matrix of returns. |
| **Volatility** | $\sigma_i, \sigma_p$ | Standard deviation of asset or portfolio returns (annualized when reported as a metric). |
| **Horizon** | $H$ | Forward target window for a forecast or estimate (e.g., `1D`, `21D`). |
| **Portfolio Weights** | $w \in \mathbb{R}^N$ | Allocation vector summing to budget (default $\sum_i w_i = 1.0$, long-only $w_i \ge 0$). |
| **Turnover** | $\tau_t$ | Sum of absolute weight changes at rebalance $t$: $\tau_t = \sum_i |w_{i,t}^+ - w_{i,t}^-|$.[^turnover-def] |
| **Rebalancing** | — | Recomputing and applying target portfolio weights on a declared schedule (`daily`, `weekly`, `monthly`, `quarterly`). |
| **Optimizer** | — | Module computing weights $w$ from inputs ($\mu$, $\Sigma$, constraints). |
| **Backtest** | — | Historical simulation using a defined rebalancing, warm-up, and transaction cost model. |
| **Benchmark** | — | Reference strategy (e.g., `equal_weight`) run under identical calendar and cost rules. |
| **Experiment** | — | Single immutable recorded run: resolved config + `data_version` + `code_version` + metrics + artifacts. |
| **Data Version** | — | Immutable content-addressed identifier (e.g., SHA-256 hash + manifest) for an input dataset snapshot. |
| **Contract** | — | Normative input/output schema, Python `Protocol`, and invariants a module role must uphold. |

[^return-def]: Simple return: $r_{i,t} = P_{i,t}/P_{i,t-1} - 1$; Log return: $r_{i,t} = \ln(P_{i,t}/P_{i,t-1})$.
[^turnover-def]: $w_{i,t}^-$ denotes pre-rebalance drifted weight and $w_{i,t}^+$ denotes post-rebalance target weight.
