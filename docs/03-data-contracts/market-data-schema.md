# Market Data Schema

Canonical schemas for market data flowing through the pipeline. All modules downstream of Data Management consume these schemas.

## 1. Asset identifier

- Field: `asset_id` (string). Example: `AAPL`, `BTC-USD`.
- Stable within a dataset; mapping to provider-specific symbols lives in source config, not in core logic.

## 2. Price panel (canonical)

Represents adjusted prices per asset over time.

| Field | Type | Required | Notes |
|---|---|---|---|
| `date` | date/datetime (UTC-normalized) | yes | index; sorted ascending; unique per row |
| `<asset_id>` columns | float | yes (per universe) | adjusted close price; > 0 |

**Long-form equivalent** (allowed at ingestion, normalized before downstream use):

| Field | Type | Required |
|---|---|---|
| `date` | date/datetime | yes |
| `asset_id` | string | yes |
| `adj_close` | float | yes |
| `open/high/low/close/volume` | float | optional (raw layer) |

**Metadata (required):**
- `data_version`: immutable id/hash of the snapshot.
- `frequency`: `daily|weekly|monthly` (or explicit calendar).
- `source`: provider/config identifier.
- `currency` (optional, but required for multi-currency datasets).
- `calendar` / timezone note.

## 3. Return panel (canonical)

| Field | Type | Required | Notes |
|---|---|---|---|
| `date` | date/datetime | yes | index; aligned to price panel |
| `<asset_id>` columns | float | yes | return for the period ending at `date` |

**Metadata (required):**
- `return_type`: `simple` (default) or `log`.
- `frequency`: same as source prices.
- `data_version`: derived-from price data version.
- `formula` (declarative): e.g., `simple = p_t / p_{t-1} - 1`.

## 4. Expected return vector (`mu`)

| Field | Type | Required |
|---|---|---|
| `asset_id` | string | yes |
| `expected_return` | float | yes |

Metadata: `horizon`, `return_type`, `annualized` (bool), `method`, `params`, `generated_at`.

## 5. Covariance matrix (`Sigma`)

- N x N matrix with `asset_ids` as both row and column labels, identical order.
- Values: covariance of returns (per frequency unit) unless `annualized: true`.
- Metadata: `frequency`, `annualized`, `method`, `params`, `window`, `generated_at`.

## 6. Portfolio weights

| Field | Type | Required |
|---|---|---|
| `asset_id` | string | yes |
| `weight` | float | yes |

Metadata: `as_of` (decision date), `method`, `constraints`, `budget`.

## 7. Validation rules (Data Management)

- No duplicate `(date, asset_id)`.
- Dates sorted ascending; frequency consistent (or gaps explicitly reported).
- Prices finite and > 0.
- Return panel universe matches requested universe (missing assets reported).
- Missing values handled by an explicit policy (`drop`, `ffill` limited, `raise`) recorded in metadata — never silent.
- No look-ahead adjustments applied without recording the rule.

## 8. Conventions

- **Default price:** adjusted close.
- **Default return:** simple return.
- **Annualization:** `mean * periods_per_year`, `vol * sqrt(periods_per_year)`; `periods_per_year` derived from declared frequency (e.g., 252 daily, 52 weekly, 12 monthly) and stated explicitly.
- **Timezone:** normalize to UTC for timestamps; date-only series use exchange/calendar convention declared in metadata.
