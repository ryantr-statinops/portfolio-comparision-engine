# Reproducibility

## Goal

Given a recorded run, another person (or CI) can reproduce the same result.

> Target: **same config + same data version + same code version (+ same seed) => same result**.

## Required capture (per run)

| Item | Why |
|---|---|
| Full resolved config | Exact parameters and component selections |
| `data_version` + data manifest | Exact input snapshot |
| Code version (git commit SHA) | Exact logic |
| Component/implementation names + versions | Exact algorithms |
| Random seed(s) | Control stochasticity |
| Environment metadata | Python version, OS, key package versions |
| Output metrics | The result to compare |
| Artifacts | Weights, covariances, forecasts, equity curve, reports |
| Execution timestamps + status | Audit trail |

## Reproducibility levels

- **Level 1 (MVP):** config + data hash + local code state recorded; manual re-run.
- **Level 2:** git commit pinned, lockfile, seeded, deterministic pipeline.
- **Level 3:** MLflow-tracked runs with artifact store and environment capture.

## Rules

- Record the **resolved** config, not only user-provided overrides.
- Never rely on implicit defaults that are not serialized.
- Stochastic models must accept and log `seed`.
- Data preprocessing is part of the experiment (policy recorded).
- A comparison is only valid when universe, date range, frequency, and cost model are aligned (or differences are explicit).

## Non-determinism sources (watch list)

- Neural network training (GPU/CUDA nondeterminism) — record seed + runtime.
- Floating point order differences — enforce stable asset ordering.
- External API data changing over time — pin via `data_version`.
- Parallel execution ordering — aggregate deterministically.
