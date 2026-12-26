# Dataset Versioning

Reproducibility requires that an experiment can be tied to the exact input data it used.

## Goals

- Identify the exact dataset snapshot used by a run.
- Detect when data changes (provider revision, re-download, corporate action update).
- Allow re-running an experiment against the same data version.

## Data version identifier

Each canonical dataset/panel produced by Data Management carries a `data_version`:

- **File-based (CSV/Parquet):** content hash (e.g., SHA-256 of canonicalized file or partition manifest) + source path + extraction timestamp.
- **API-based:** provider + query (universe, range, fields) + extraction timestamp + response hash or provider revision id when available.
- **Composite:** when a run uses multiple sources, `data_version` is a manifest of component versions.

`data_version` is immutable. A new fetch that produces different content gets a new version.

## What to record per run

- `data_version` (required).
- Source config (provider/type, path or query) — secrets redacted.
- Universe (asset_ids) and date range.
- Frequency, return type, adjustment policy.
- Preprocessing steps applied (missing-value policy, alignment rule, outlier handling).
- Row/column counts and basic stats (min/max date, asset count) for quick sanity checks.

## Storage layout (target)

```
data/
  raw/                  # immutable vendor/source extracts (optional, gitignored)
  processed/            # canonical panels (parquet) — source of truth
  manifests/            # data version manifests (json/yaml)
```

- Raw data is treated as immutable input; processed panels are derived and versioned.
- Large data files are not committed; manifests (with hashes/metadata) are.
- Parquet files + manifests are the source of truth. DuckDB (embedded, optional) may index/query these files for analytics; it is not a required service or the record of truth.

## Lineage

A `ReturnPanel` records the `data_version` of the `PricePanel` it was derived from, plus the transform config (return type, fill policy). This forms a simple lineage chain:

`source extract -> price panel (data_version) -> return panel (derived_version) -> experiment run`

## Phase guidance

- **Phase 1 (MVP):** local Parquet/CSV + manifest file with content hash and config; sufficient for reproducibility.
- **Phase 2+:** optional embedded DuckDB analytics/query layer over Parquet and run/metric tables (not required; not a server); optional DVC or object storage for large datasets.
- **Phase 3:** integrate data version into MLflow run tags/artifacts (MLflow backend: file store or SQLite, not DuckDB).
