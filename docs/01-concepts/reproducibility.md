---
id: exp-reproducibility
title: "Reproducibility"
status: normative
phase: phase-1
target_src: src/engine/experiments/
depends_on:
  - docs/01-concepts/design-principles.md
  - docs/03-reference/data/dataset-versioning.md
---

# Reproducibility

$$
\text{Resolved Config} + \text{Data Version} + \text{Code Version (Git SHA)} + \text{Seed} \implies \text{Exact Same Result}
$$

## Required Capture Per Run

| Artifact / Field | Purpose |
|---|---|
| `resolved_config.yaml` | Exact defaults, parameters, and component selections |
| `data_version` + manifest | Immutable input snapshot identity |
| `git_sha` & package versions | Exact code & environment state |
| `seed` | Controls stochastic estimators |
| `metrics.json` & artifacts | Weights, covariances, equity curve, plots |

## Reproducibility Levels

| Level | Target Phase | Guarantees |
|---|---|---|
| **Level 1 (MVP)** | Phase 1 | Resolved config + `data_version` SHA-256 + local run folder |
| **Level 2** | Phase 2 | Pinned `uv.lock`, git SHA check, seeded deterministic pipeline |
| **Level 3** | Phase 3 | MLflow tracking (file store / SQLite) + artifact store |

> [!CAUTION]
> **Non-Determinism Watch List:** GPU/CUDA kernels, unordered asset sets, unpinned external APIs, and parallel aggregation order. Always enforce sorted `asset_ids` and record `seed`.

## Determinism Checklist

- [ ] Config serialized in resolved form (no implicit runtime defaults).
- [ ] `asset_ids` explicitly sorted/preserved across every module boundary.
- [ ] Stochastic models accept and log `seed`.
- [ ] Comparisons enforce identical `universe`, `date_range`, `frequency`, and `cost` model.
