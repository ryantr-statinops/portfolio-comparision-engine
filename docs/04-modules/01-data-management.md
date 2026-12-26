# Module 01 — Data Management

## Responsibility

Ingest market data from multiple sources, validate it, preprocess it into canonical panels, and serve it to downstream modules.

## Contract (summary)

- Input: `DataSourceConfig` + `UniverseSpec`.
- Output: `PricePanel`, `ReturnPanel`, `ValidationReport`.
- Full contract: [`../02-architecture/module-contracts.md`](../02-architecture/module-contracts.md#1-data-management-contract).

## Sub-components

| Component | Role |
|---|---|
| Ingestion adapters | Read CSV / Parquet / API into a raw frame |
| Validator | Schema/range/duplication/gap checks (e.g., Pandera) |
| Preprocessor | Alignment, missing-value policy, corporate-action/adjustment handling |
| Return builder | Compute simple/log returns from price panel |
| Dataset store | Persist canonical panels + manifest (data version) |

## Planned implementations / adapters

- CSV ingestion.
- Parquet ingestion.
- API ingestion (provider-specific adapters; e.g., yfinance/other — selected by config).
- Validation: Pandera schemas.
- Storage: local Parquet/CSV + manifest (default, source of truth). DuckDB optional for embedded SQL query/analytics over canonical panels (not required).

## Configuration (example shape)

```yaml
data:
  source:
    type: csv            # csv | parquet | api
    path: data/raw/prices.csv
  universe:
    asset_ids: [AAPL, MSFT, GOOG]
  date_range:
    start: 2018-01-01
    end: 2024-12-31
  frequency: daily
  price_field: adj_close
  return_type: simple    # simple | log
  missing_policy: drop   # drop | ffill | raise
```

## Edge cases / rules

- Missing values: policy must be explicit and recorded; never silent forward-fill by default.
- Calendar alignment: inner-join across assets by default; alternatives explicit.
- Non-trading days / gaps: reported in `ValidationReport`.
- Corporate actions: use adjusted prices by default; document when unadjusted.
- Survivorship/look-ahead bias: warn/document when universe is selected with hindsight.
- No hardcoded tickers or paths inside module logic.

## Out of scope

- Forecasting, risk estimation, optimization, backtesting.
