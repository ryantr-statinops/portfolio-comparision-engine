# Module 06 — Experiment Management

## Responsibility

Track experiments, record configurations/results/artifacts, and enable reproducible comparison across runs.

## Contract (summary)

- Interface: `record(run: ExperimentRun) -> RunRecord`, `compare(run_ids) -> ComparisonReport`
- Full contract: [`../02-architecture/module-contracts.md`](../02-architecture/module-contracts.md#6-experiment-management-contract).

## What an experiment captures

- Input dataset identity + `data_version`.
- Component selections (which estimator/optimizer implementations).
- Full resolved parameters/config.
- Code version (git commit) + environment metadata.
- Random seed (when applicable).
- Metrics and output artifacts.
- Execution timestamps and status.

## Planned capabilities

| Capability | Phase |
|---|---|
| Local run record (JSON/YAML + artifacts folder) | Phase 1-2 |
| MLflow experiment tracking | Phase 3 |
| Side-by-side run comparison (CLI/notebook/report) | Phase 2-3 |
| Model/dataset version tagging | Phase 2-3 |
| Artifact store (weights, cov, forecasts, plots) | Phase 2-3 |

## MLflow mapping (Phase 3)

| PortfolioLab concept | MLflow concept |
|---|---|
| Experiment name | Experiment |
| Run | Run |
| Config/params | Params / tags |
| Metrics | Metrics |
| Weights/plots/reports | Artifacts |
| Data version / code version | Tags |

MLflow is optional and local-first in engine mode: use a file store or SQLite backend (not DuckDB), with artifacts stored locally or in the MLflow artifact store. No web platform UI is required; runs are compared via CLI, notebooks, or generated reports.

## Configuration (example shape)

```yaml
experiment:
  name: mvo-vs-risk-parity
  tracking:
    backend: local          # local | mlflow
    uri: ./runs             # local path, or mlflow tracking URI (file store / SQLite)
  tags:
    dataset: us-equities-sample
```

## Edge cases / rules

- Runs are immutable once finalized; re-runs create a new run id.
- A failed run still records config + error + partial artifacts for debugging.
- Comparison must be "apples to apples": surface data version / date range / universe differences.
- Secrets (API keys) never stored in run records.

## Out of scope

- Computing metrics (Module 05) — consumes them.
- Model training itself (Modules 02/03).
