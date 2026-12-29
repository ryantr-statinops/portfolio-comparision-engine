---
id: phase-1-plan
title: "Phase 1 — MVP Execution Plan"
status: draft
phase: phase-1
target_src: src/engine/
---

# Phase 1 — MVP: Execution Plan

**Goal:** a runnable research loop in `src/engine/`: data → optimizer → backtest → metrics → run record → CLI.
**Exit:** two optimizer configs on one dataset, compared reproducibly via library/CLI.
**Starting point:** repo is docs-only (no `src/`, no `pyproject.toml`, no tests).

> [!IMPORTANT]
> Proposed location: after approval, these 3 files go to `docs/05-roadmap/phase-N-*.md` as living checklists. For now they sit here for review.

## Milestones (each = a few small commits, tests first)

| # | Milestone | Deliverables | Done when |
|---|---|---|---|
| 1.0 | Scaffold | `pyproject.toml` (pandas, numpy, scipy, cvxpy, pandera, pyyaml, matplotlib, typer/argparse, pytest, ruff, mypy), `src/engine/` package, `tests/`, CI workflow | `pytest` and `ruff` pass on empty skeleton |
| 1.1 | Core contracts | Registry (ADR-0002), config loader (YAML), error taxonomy, shared types per `03-reference/module-contracts.md` | Registry register/lookup tests pass |
| 1.2 | Data (`engine/data/`) | CSV/Parquet loaders, Pandera schema (`market-data-schema.md`), SHA-256 manifest (`dataset-versioning.md`), invariant errors | Spec §8 acceptance tests pass; same file → same hash |
| 1.3 | Baseline estimators & optimizers | `historical_mean`, covariance (`sample`, `ledoit_wolf`), historical tail risk; optimizers (`min_variance`, `mean_variance`, `risk_parity`) behind one interface | Weights sum to 1, ≥0; known-solution unit tests; infeasible → typed error |
| 1.4 | Backtest (`engine/evaluation/`) | Rebalance loop, `warm_up_window`, no look-ahead, turnover cost | Look-ahead test and cost test pass |
| 1.5 | Metrics & basic report | Canonical metrics from `metrics-catalog.md` + basic `report.py` | Match hand-computed fixtures |
| 1.6 | Run records + plots | `./runs/<id>/` (config, manifest hash, metrics, series), matplotlib equity/drawdown/weights | Re-run with same seed/config gives identical metrics |
| 1.7 | CLI `portfoliolab` | `run`, `compare` commands | End-to-end exit-criteria test on a small fixture dataset |
| 1.8 | Docs sync | Tick roadmap boxes, update module docs/traceability matrix | Links valid |

```mermaid
flowchart LR
A[1.0 Scaffold]-->B[1.1 Contracts]-->C[1.2 Data]
B-->D[1.3 Optimizers]
C-->E[1.4 Backtest]
D-->E-->F[1.5 Metrics]-->G[1.6 Run records]-->H[1.7 CLI]-->I[1.8 Docs]
```
1.2 and 1.3 can run in parallel.

## Risks / decisions
- CLI library: typer vs argparse (proposal: argparse, no extra dependency).
- Solver: CVXPY default solver for MVO; risk parity via scipy SLSQP or CVXPY log-barrier.
- Need small synthetic fixture dataset committed under `tests/fixtures/`.
