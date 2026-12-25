# ADR-0001: ADR Template

- **Status:** accepted
- **Date:** 2026-12-25
- **Deciders:** project maintainers

## Context

We need a consistent way to record architecture decisions so future contributors understand why contracts, technologies, and patterns were chosen.

## Decision

Use lightweight Architecture Decision Records in `docs/07-decisions/`, one file per decision, following this template.

## Template (copy for new ADRs)

```markdown
# ADR-XXXX: Title

- **Status:** proposed | accepted | superseded | deprecated
- **Date:** YYYY-MM-DD
- **Deciders:** ...
- **Supersedes:** (optional)
- **Superseded by:** (optional)

## Context
What is the problem and why does it matter?

## Decision
What was decided?

## Alternatives considered
- Option A — pros/cons
- Option B — pros/cons

## Consequences
- Positive:
- Negative / trade-offs:
- Follow-up actions:
```

## Consequences

- Positive: decisions are traceable; contract changes become explicit.
- Trade-off: small overhead per significant decision.
