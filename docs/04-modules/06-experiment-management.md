---
id: mod-06-experiment-management
title: "Module 06 — Experiment Management"
status: normative
phase: phase-1
target_src: src/engine/experiments/
target_tests: tests/experiments/
depends_on:
  - docs/02-architecture/module-contracts.md
  - docs/05-experiments/reproducibility.md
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
├── base.py              # ExperimentTrackerProtocol
├── local_store.py       # Phase 1–2: ./runs/<run_id>/ JSON + Parquet/PNG artifacts
├── mlflow_store.py      # Phase 3: MLflow file store / SQLite backend
└── compare.py           # Cross-run comparison & apples-to-apples guard
```

## 3. Run Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> Pending : assign run_id & resolved_config
    Pending --> Running : attach data_version & git_sha
    Running --> Finalized : persist metrics & artifacts (immutable)
    Running --> Failed : record error & partial artifacts
    Finalized --> [*]
    Failed --> [*]
```
