# Design

## Context

See proposal.md for the change motivation and scope. The repository currently has no borrower implementation or domain model.

## Goals / Non-Goals

**Goals:**
- Represent the stated borrower institution record fields.
- Represent the institution categories used to determine borrowing eligibility.

**Non-Goals:**
- Add borrower fields or institution categories not specified in the proposal.
- Define additional eligibility rules or loan history behavior.

## Decisions

- Model each borrower institution with its name, address, contact details, previous loan history, and institution category.
- Derive borrowing eligibility from the institution category using only museum, foundation, and public institution.
- Alternative considered: storing borrowing eligibility directly on the institution record; rejected because the requirement defines eligibility by category.

## Risks / Trade-offs

- [Unknown implementation technology] -> Keep the design technology-neutral until implementation selects a concrete stack.
- [Institution categories may be inconsistent] -> Represent the category as a constrained set limited to the three stated categories.

## Migration Plan

No existing implementation or data migration is identified.
