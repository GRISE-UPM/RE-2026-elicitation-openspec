# Design

## Context

See proposal.md for motivation and scope. The repository has artwork and borrower management specifications, but no existing loan request implementation.

## Goals / Non-Goals

**Goals:**
- Represent the stated loan request data and timing constraints.
- Represent the registrar head approval and regional authorisation check.
- Represent overlap priority by closeness to the artwork's return date.

**Non-Goals:**
- Invent a separate deadline rule, approval rule, tie-breaker, or priority policy.
- Define the meaning of "approximately" for review duration beyond the stated 60-day period.
- Resolve overlap cases without enough return-date proximity information.

## Decisions

- Store request source, exhibition details, requested artworks, requested borrowing dates, and arrival date.
- Use a 30-day minimum submission lead time, with arrival at least 30 days before exhibition opening.
- Represent review time as approximately 60 days rather than a stricter guaranteed duration.
- Model approval as an action by the head of the registrar's office gated by the regional authorisation check.
- For overlaps, use closeness to the artwork's return date as the stated priority factor and leave unresolved cases explicit.

## Risks / Trade-offs

- [No precise interpretation of approximately 60 days] -> Preserve it as approximately 60 days until the stakeholder provides a stricter rule.
- [Tie-breakers and other overlap details are unresolved] -> Preserve unresolved cases without adding decision rules.

## Open Questions

- How should ties or insufficient return-date information be resolved when overlapping requests otherwise appear equivalent?

## Migration Plan

No existing implementation or data migration is identified.
