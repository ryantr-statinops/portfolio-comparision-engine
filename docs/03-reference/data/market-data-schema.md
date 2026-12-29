---
id: data-market-schema
title: "Market Data Schema"
status: normative
phase: phase-1
target_src: src/engine/contracts/data.py
depends_on:
  - docs/03-reference/glossary.md
---

# Market Data Schema

Canonical schemas for all market data flowing through `src/engine/`.

## 1. Asset Identifier

- `asset_id`: non-empty `str` (e.g., `AAPL`, `BTC-USD`).
- Provider symbol mapping lives in source config, never in core logic.

## 2. Canonical Panels

### `PricePanel`
- Index: `date` (UTC-normalized `datetime`/`date`, strictly ascending, unique).
- Columns: `<asset_id>` floats (`adj_close > 0`).
- Required metadata: `data_version`, `frequency` (`daily|weekly|monthly`), `source`, optional `currency`.

### `ReturnPanel`
- Index & columns aligned to `PricePanel`.
- Required metadata: `return_type` (`simple|log`), `frequency`, `data_version` (derived from `PricePanel`).

## 3. Return & Annualization Formulas

**Simple return** (default):
$$
r_{i,t}^{\text{simple}} = \frac{P_{i,t}}{P_{i,t-1}} - 1
$$

**Log return** (when declared in config):
$$
r_{i,t}^{\text{log}} = \ln\!\left(\frac{P_{i,t}}{P_{i,t-1}}\right)
$$

**Annualization** (with `N` = `252` daily, `52` weekly, `12` monthly):
$$
\mu_{\text{ann}} = \bar{r} \cdot N, \qquad \sigma_{\text{ann}} = \sigma_r \cdot \sqrt{N}
$$

## 4. Expected Return (`mu`), Covariance (`Sigma`), and Weights

- **`mu`:** `asset_id -> float`, aligned to `asset_ids`, accompanied by `horizon`, `annualized`, `method`, `generated_at`.
- **`Sigma`:** $N \times N$ symmetric PSD matrix with identical `asset_ids` row/column order.
- **`weights`:** `asset_id -> float` with `as_of`, `method`, `constraints`, `budget`.

## 5. Validation Rules & Conventions

> [!WARNING]
> **No Silent Forward-Fill or Look-Ahead:** Missing-value policies (`drop`, `ffill` with max limit, `raise`) must be explicitly declared and recorded in metadata.

- No duplicate `(date, asset_id)` entries.
- Dates sorted strictly ascending; calendar gaps reported in `ValidationReport`.
- Adjusted close prices must be finite and $> 0$.
- Timestamps normalized to **UTC ISO-8601**; date-only series declare exchange calendar convention in metadata.
