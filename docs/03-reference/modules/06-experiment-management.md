---
id: mod-06-experiment-management
title: "Module 06 — Experiment Management"
status: normative
phase: phase-1
target_src: src/engine/experiments/
target_tests: tests/experiments/
depends_on:
  - docs/03-reference/module-contracts.md
  - docs/01-concepts/reproducibility.md
---

# Module 06 — Experiment Management

> [!NOTE]
> **Role:** Record immutable experiment runs, store artifacts, and compare runs reproducibly.  
> **Target Package:** `src/engine/experiments/` | **Test Suite:** `tests/experiments/`

## 1. Scope & Boundaries

- **Owns:** Run lifecycle management, local JSON/YAML + artifact persistence, MLflow tracking adapter (Phase 3), side-by-side run comparison.
- **Does NOT own:** Metric computation (`05`), model training (`02`/`03`).

## 2. Target Package Layout (`src/engine/experiments/`)

```text
src/engine/experiments/
├── __init__.py
├── base.py              # Shared helpers & redaction (implements contracts/experiments.py)
├── local_store.py       # Phase 1–2: ./runs/<run_id>/ JSON + Parquet/PNG artifacts
├── mlflow_store.py      # Phase 3: MLflow file store / SQLite backend
└── compare.py           # Phase 3: Cross-run comparison & apples-to-apples guard
```

## 3. Run Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> Pending : assign run_id & resolved_config
    Pending --> Running : attach data_version & code_version
    Running --> Finalized : persist metrics & artifacts (immutable)
    Running --> Failed : record error & partial artifacts
    Finalized --> [*]
    Failed --> [*]
```

## 4. MLflow Mapping (Phase 3)

| PortfolioLab Concept | MLflow Concept | Backend Note |
|---|---|---|
| Experiment Name | Experiment | File store or SQLite (never DuckDB) |
| `RunRecord` | Run | Immutable once finalized |
| `resolved_config` | Params & JSON Artifact | Secrets redacted |
| `MetricsReport` | Metrics | Float scalars |
| `data_version`, `code_version` | Tags | Lineage tracking |

## 5. Invariants & Error Taxonomy

> [!IMPORTANT]
> **Immutability & Security:** Finalized runs are read-only; re-runs create a new `run_id`. API keys/secrets must never be persisted in run records.

- `compare(run_ids)` surfaces differences in `data_version`, `universe`, or `date_range` to prevent invalid apples-to-oranges comparisons.

## 6. Configuration Schema

```yaml
experiment:
  name: mvo-vs-risk-parity
  tags: {phase: mvp}

tracking:
  backend: local          # local | mlflow (Phase 3)
  uri: ./runs
```

## 7. Acceptance & Verification Tests

- [ ] `test_local_store.py`: Persists `resolved_config.yaml`, `metrics.json`, and artifacts; rejects overwrite of finalized run.
- [ ] `test_reproducibility.py`: Re-running identical `resolved_config` + `seed` + `data_version` produces identical metrics.
- [ ] `test_compare.py` (Phase 3): Flags `data_version` or `universe` mismatch across runs.
