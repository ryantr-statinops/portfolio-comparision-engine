---
id: arch-data-flow
title: "Data Flow"
status: normative
phase: phase-1
target_src: src/engine/pipeline/
depends_on:
  - docs/02-architecture/system-architecture.md
---

# Data Flow

## End-to-End Pipeline

```mermaid
flowchart LR
    Src["Market Data<br/>(CSV / Parquet / API)"] --> M01["01. Data Management<br/>validate · clean · align"]
    M01 --> Panels["Canonical PricePanel<br/>& ReturnPanel"]

    Panels --> M02["02. Forecasting (optional)<br/>estimate mu"]
    Panels --> M03["03. Risk Modeling (optional)<br/>estimate Sigma / VaR"]

    M02 -->|"mu"| M04["04. Optimization<br/>solve weights w"]
    M03 -->|"Sigma"| M04
    Panels -.->|"historical direct"| M04

    M04 -->|"weights"| M05["05. Strategy Evaluation<br/>backtest · metrics"]
    Panels --> M05

    M05 -->|"metrics & curves"| M06["06. Experiment Mgmt<br/>immutable RunRecord"]
```

## Stage Details

1. **Ingest & Preprocess (`01`) — Required:** Load source → validate schema → apply explicit missing-value policy → align calendars → compute `ReturnPanel` with `data_version`.
2. **Return Estimation (`02`) — Optional:** Consume `ReturnPanel` (+ `horizon`, `params`) → emit `ExpectedReturnResult` ($\mu$). Bypassed when optimizer does not need $\mu$ (e.g., `min_variance`, `risk_parity`).
3. **Risk Estimation (`03`) — Optional / Configurable:** Consume `ReturnPanel` → emit `CovarianceResult` ($\Sigma$) and/or `TailRiskResult`.
4. **Portfolio Optimization (`04`) — Required:** Consume $\mu$ (optional), $\Sigma$ (optional), constraints, and `current_weights` → emit `OptimizationResult`.
5. **Backtesting & Evaluation (`05`) — Required:** Execute rolling/periodic rebalance over `PricePanel`/`ReturnPanel` → apply transaction costs → compute `MetricsReport` and benchmark delta.
6. **Experiment Tracking (`06`) — Required:** Persist resolved config + `data_version` + git SHA + metrics + artifacts to local store (or MLflow in Phase 3).
