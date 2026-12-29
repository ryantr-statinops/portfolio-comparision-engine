---
id: data-versioning
title: "Dataset Versioning"
status: normative
phase: phase-1
target_src: src/engine/data/store.py
depends_on:
  - docs/03-reference/data/market-data-schema.md
---

# Dataset Versioning

Every canonical panel carries an immutable `data_version` so experiments are strictly reproducible.

## Data Lineage

```mermaid
erDiagram
    RAW_SOURCE ||--o{ PRICE_PANEL : ingests
    PRICE_PANEL ||--o{ RETURN_PANEL : derives
    PRICE_PANEL ||--|| DATA_MANIFEST : records
    RETURN_PANEL ||--o{ EXPERIMENT_RUN : feeds

    DATA_MANIFEST {
        string data_version PK
        string source_type
        string content_sha256
        string frequency
        int row_count
        string created_at_utc
    }
```

## Version Computation

- **File-based (CSV/Parquet):** SHA-256 hash of canonicalized content + source metadata.
- **API-based:** Provider + query parameters + extraction UTC timestamp + response hash.
- **Storage layout:** `data/raw/` (gitignored), `data/processed/*.parquet` (source of truth), `data/manifests/*.json` (committed or archived).

<details>
<summary>Example Data Manifest JSON</summary>

```json
{
  "data_version": "sha256:9f86d081884c7d659a2feaa0c55ad015",
  "source": {"type": "csv", "path": "data/raw/prices.csv"},
  "universe": ["AAPL", "MSFT", "GOOG"],
  "date_range": {"start": "2018-01-01", "end": "2024-12-31"},
  "frequency": "daily",
  "return_type": "simple",
  "missing_policy": "drop",
  "row_count": 1760
}
```

</details>

## Phase Guidance

- **Phase 1 (MVP):** Local Parquet/CSV + JSON manifest with SHA-256 hash.
- **Phase 2+:** Optional embedded DuckDB analytics over Parquet + manifests.
- **Phase 3:** Attach `data_version` as MLflow run tags (file store or SQLite backend).
