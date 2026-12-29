---
name: grill-with-docs
description: "Interactive design interview to resolve ambiguities before coding a new module or trade-off, capturing crystallized decisions into docs/04-decisions/ and domain terms."
metadata:
  source: adapted from mattpocock/skills (grill-with-docs + domain-modeling)
  group: design
---

# Grill With Docs

Use before implementing a complex module, changing a public contract, or making a hard-to-reverse architectural choice.

---

## 1. Relentless Design Interview

1. **Resolve One Branch at a Time:** Ask focused questions to surface hidden assumptions (edge cases, missing data, masking, numerical stability, computational cost, transaction cost assumptions).
2. **Explore the Codebase First:** Check `configs/*.yaml`, `docs/03-reference/modules/`, and `docs/03-reference/module-contracts.md` before asking the user questions that the repo already answers.
3. **Stress-Test Quantitative Invariants:**
   - How does this behave on warmup boundaries or missing tickers?
   - Is it strictly causal over `[t-W, t]`?
   - Does it preserve `purge_days >= horizon_days`?

---

## 2. Capture Decisions & Terms

- **ADRs (`docs/04-decisions/`):** Create a new numbered ADR (`adr-000N-<slug>.md`) and update `docs/04-decisions/README.md` **only** when a decision is:
  1. Hard to reverse,
  2. Surprising without context, and
  3. The result of a real trade-off between viable alternatives.
- **Contracts (`docs/03-reference/module-contracts.md` & `docs/03-reference/data/`):** If the interview resolves a schema, config key, or data boundary, update the corresponding contract doc cleanly before coding.
- **Domain Terminology:** Keep terminology consistent across code, YAML configs, and specs (e.g., `purge_days` vs `embargo_days`, `Rank IC` vs `Pearson IC`, `net-of-cost Sharpe`).
