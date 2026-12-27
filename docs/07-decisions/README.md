# Architecture Decision Records (ADR)

ADRs capture significant architecture decisions for PortfolioLab.

## When to write an ADR

- Changing a module contract.
- Choosing a core dependency or storage/tracking technology.
- Introducing a new cross-cutting pattern (registry, config schema, versioning scheme).
- Any decision that is hard to reverse or affects multiple modules.

## Naming

`adr-XXXX-short-title.md` (zero-padded, sequential).

## Status values

`proposed` | `accepted` | `superseded` | `deprecated`

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](adr-0001-template.md) | ADR Template | accepted |
| [0002](adr-0002-in-process-engine-and-registry.md) | In-Process Engine (`src/engine/`) and Registry Pattern | accepted |
| [0003](adr-0003-storage-and-tracking-backends.md) | Parquet + Manifests & Local-First Tracking | accepted |

Add new rows as decisions are made.
