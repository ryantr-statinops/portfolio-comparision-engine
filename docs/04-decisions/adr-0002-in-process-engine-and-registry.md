---
id: adr-0002
title: "ADR-0002: In-Process Engine (src/engine) and Registry Pattern"
status: accepted
phase: phase-1
target_src: src/engine/pipeline/
---

# ADR-0002: In-Process Engine (`src/engine/`) and Registry Pattern

- **Status:** accepted
- **Date:** 2026-12-27
- **Deciders:** project maintainers

## Context

PortfolioLab needs to support library usage, CLI execution, and Jupyter notebooks while keeping estimators and optimizers cleanly swappable without microservice overhead.

## Decision

1. Run the entire pipeline **in-process** inside Python under `src/engine/` (CLI entrypoint `portfoliolab`), returning DataFrames, `EvaluationResult`, and `matplotlib` artifacts.
2. Enforce **Protocol-based contracts** in `src/engine/contracts/` and resolve concrete implementations via a **central string-keyed registry** in `src/engine/pipeline/registry.py`.
3. Place `horizon` at the top level of `return_estimator` config (`return_estimator.horizon`) rather than inside `params`.

## Alternatives Considered

- **Microservice / REST API + React UI:** Rejected for current scope; adds deployment, serialization, and maintenance overhead without improving quant research velocity.

## Consequences

- **Positive:** Zero network overhead, trivial unit testing with synthetic fixtures, easy notebook integration.
- **Trade-off:** Single-process execution; distributed compute (if ever needed) is deferred beyond Phase 3.
