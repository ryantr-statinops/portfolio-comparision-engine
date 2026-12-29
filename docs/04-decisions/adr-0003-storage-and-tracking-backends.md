---
id: adr-0003
title: "ADR-0003: Parquet + Manifests as Source of Truth & Local-First Tracking"
status: accepted
phase: phase-1
target_src: src/engine/data/store.py
---

# ADR-0003: Parquet + Manifests as Source of Truth & Local-First Tracking

- **Status:** accepted
- **Date:** 2026-12-27
- **Deciders:** project maintainers

## Context

Quantitative backtests require fast, versioned tabular panels and reproducible run tracking without mandatory external database servers.

## Decision

1. Use **local Parquet files + SHA-256 JSON manifests** (`data/processed/`, `data/manifests/`) as the canonical data source of truth.
2. Keep **DuckDB** strictly optional (Phase 2+) for embedded SQL analytics over Parquet; never require it as a server.
3. Use **local JSON/YAML + artifact directories** (`./runs/`) in Phase 1–2, and **MLflow (file store or SQLite backend)** in Phase 3.

## Consequences

- **Positive:** Zero-ops local reproducibility, git-friendly manifests, clean upgrade path to MLflow.
- **Trade-off:** Not designed for multi-user concurrent remote writes.
