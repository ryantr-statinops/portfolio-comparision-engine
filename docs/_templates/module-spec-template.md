---
id: mod-XX-<slug>
title: "Module XX — <Module Name>"
status: draft | normative | deprecated
phase: phase-1 | phase-2 | phase-3
target_src: src/engine/<package>/
target_tests: tests/<package>/
depends_on:
  - docs/02-architecture/module-contracts.md
---

# Module XX — <Module Name>

> [!NOTE]
> **Role:** One-sentence summary of this module's single responsibility.  
> **Target Package:** `src/engine/<package>/` | **Test Suite:** `tests/<package>/`

---

## 1. Scope & Boundaries

- **Owns:** What this module is strictly responsible for.
- **Does NOT own:** Responsibilities delegated to upstream/downstream modules.
- **Phase coverage:** Which capabilities ship in Phase 1 (MVP) vs Phase 2–3.

## 2. Target Package Layout (`src/engine/`)

```text
src/engine/<package>/
├── __init__.py          # Public exports
├── base.py              # Protocol / ABC & shared helpers
├── registry.py          # Name-to-implementation registry
└── <impl>.py            # Concrete implementations
```

## 3. Architecture & Internal Flow

```mermaid
flowchart LR
    In["Contract Input"] --> Core["Module Core"] --> Out["Contract Output"]
```

## 4. Public API & Contracts

```python
from typing import Protocol


class ExampleProtocol(Protocol):
    name: str

    def run(self, data: object, config: object) -> object: ...
```

## 5. Mathematical Specification

$$
y = f(x)
$$

## 6. Invariants & Error Taxonomy

> [!IMPORTANT]
> State normative pre-conditions and post-conditions that every implementation must uphold.

| Exception / Error | Trigger Condition | Handling |
|---|---|---|
| `ContractValidationError` | Invalid input schema or missing required field | Fail fast before compute |

## 7. Configuration Schema

```yaml
component_key:
  name: example_impl
  params:
    param_a: 1
```

## 8. Acceptance & Verification Tests

- [ ] **Contract test:** Validates output schema, ordering, and metadata fields.
- [ ] **Determinism test:** Identical inputs + seed produce identical outputs.
- [ ] **Edge-case test:** Handles empty/NaN/infeasible inputs per error taxonomy.
