---
id: docs-conventions
title: "Documentation Frontmatter & GFM Conventions"
status: normative
phase: phase-1
target_src: docs/
---

# Documentation Conventions

This guide defines the authoring standards for all files under `docs/`.

## 1. YAML Frontmatter

Every specification, architecture doc, and ADR should begin with a YAML frontmatter block:

| Field | Required | Values | Purpose |
|---|---|---|---|
| `id` | yes | kebab-case string | Stable identifier for cross-referencing |
| `title` | yes | string | Human-readable title |
| `status` | yes | `draft` \| `normative` \| `deprecated` | Contract maturity |
| `phase` | yes | `phase-1` \| `phase-2` \| `phase-3` | Target delivery phase |
| `target_src` | optional | `src/engine/...` | Mapped implementation path |
| `depends_on` | optional | list of doc paths | Upstream normative dependencies |

## 2. GitHub Flavored Markdown (GFM) Rules

### Mathematical Expressions (KaTeX)
- Use `$...$` for inline math with **no leading/trailing spaces** inside `$` (e.g., `$w_i$`).
- Use `` $`...`$ `` when inline math contains multiple underscores `_` that Markdown might parse as italics.
- Use `$$ ... $$` on dedicated lines for display equations (`aligned`, `cases`, `bmatrix`).
- Do **not** use `\( ... \)` or `\[ ... \]`.

### Mermaid Diagrams
- Supported types: `C4Context`, `C4Container`, `flowchart`, `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`, `erDiagram`.
- **Never hardcode colors** (`%%{init: ...}%%` or `style ... fill:...`) so GitHub Light/Dark mode auto-theming works cleanly.
- Keep diagrams under ~15–20 nodes; quote labels containing parentheses or brackets (`id["Label (info)"]`).

### GitHub Alerts
- Use `[!IMPORTANT]` for normative invariants and contract rules.
- Use `[!WARNING]` for quantitative pitfalls (look-ahead bias, non-PSD matrices, survivorship bias).
- Use `[!NOTE]` and `[!TIP]` sparingly for context and guidance.

### Collapsible Blocks & Diffs
- Wrap long JSON manifests, sample YAMLs, or full Pydantic snippets in `<details><summary>...</summary>...</details>`.
- Use `diff` fenced blocks in ADRs and guides to highlight schema/config changes.
