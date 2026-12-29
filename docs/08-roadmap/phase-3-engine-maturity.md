---
id: phase-3-plan
title: "Phase 3 — Engine Maturity Execution Plan"
status: draft
phase: phase-3
target_src: src/engine/
---

# Phase 3 — Engine Maturity & Tracking: Execution Plan

**Goal:** experiments tracked in MLflow, comparable side by side, extensible by third parties.
**Prereq:** Phase 2 done (or at least Phase 1 + 2.0).

## Milestones

| # | Milestone | Deliverables | Done when |
|---|---|---|---|
| 3.0 | Tracking interface | `Tracker` protocol; local `./runs/` becomes one backend | Phase 1/2 behaviour unchanged |
| 3.1 | MLflow backend | File store or SQLite (per ADR-0003); logs params, metrics, artifacts, manifest hash | Run appears in MLflow with matching metrics |
| 3.2 | Comparison workflows | `portfoliolab compare` over many runs; Markdown report; notebook example | Report reproducible from run IDs |
| 3.3 | Plugin registration | Entry-point group for optimizers/forecasters/risk models (per `extending-the-engine.md`) | Dummy external package registers and runs |
| 3.4 | Reporting suite | Full matplotlib set: equity, drawdown, rolling metrics, weights, turnover, attribution | Plots generated headlessly in CI |
| 3.5 | Hardening | Docs, versioned config schema, release tag | Fresh-clone quickstart works |

```mermaid
flowchart LR
A[3.0 Tracker]-->B[3.1 MLflow]-->C[3.2 Compare]-->E[3.4 Reports]
A-->D[3.3 Plugins]-->F[3.5 Hardening]
E-->F
```

## Risks
- MLflow is a heavy dependency: optional extra.
- Plugin API becomes a public contract: freeze it with an ADR before 3.3.
