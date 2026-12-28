---
name: docs-sync
description: "Keep PortfolioLab docs/ aligned with code and config changes: compare the git diff against docs/02-architecture/, docs/03-data-contracts/, docs/04-modules/, docs/05-experiments/, and docs/08-roadmap/, update affected contracts or roadmap checklists, and verify all links and commands."
metadata:
  source: adapted from kimnt93/swe-skills (docs-sync)
  group: process
---

# Docs Sync

Every implementation or config change can affect contracts, runbooks, or milestone status in `docs/`. Compare the diff against existing documentation and update only what changed.

| Task | Reference |
|---|---|
| Where each kind of documentation lives in `docs/` | [layout](references/layout.md) |

---

## Steps

1. **Compare:** Inspect `git diff <base>...HEAD` (or working tree diff) and check which `configs/*.yaml`, public module signatures in `src/engine/`, CLI entrypoints, or roadmap tasks changed.
2. **Update Targeted Docs:**
   - **Data / Contract / Schema changed:** Update `docs/02-architecture/module-contracts.md`, `docs/03-data-contracts/`, and `docs/02-architecture/traceability-matrix.md`.
   - **Setup / Testing / Config command changed:** Update `docs/06-guides/`.
   - **Milestone task completed:** Check off the completed item in `docs/08-roadmap/roadmap.md` and update `docs/README.md` status if a phase gate passed.
   - **Internal-only refactor or test addition:** No doc edit needed unless public behavior or commands changed.
3. **Keep Indexes True:** If a new doc file is added, add its link to the directory's `README.md`.
4. **Verify:** Check all modified markdown relative links, ensure math follows KaTeX (`$`/`$$`) per `docs/_templates/README.md`, and run `uv run pytest` and `uv run ruff check .`.
5. **Commit:** Commit documentation updates separately using Conventional Commits (`docs(<scope>): ...`).
