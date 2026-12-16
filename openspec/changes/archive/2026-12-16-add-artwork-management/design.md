# Design

## Context

See proposal.md for the change motivation and scope. The project is a requirements elicitation exercise; no existing artwork implementation or domain model is present in the repository.

## Goals / Non-Goals

**Goals:**
- Represent the five required artwork record fields.
- Represent the artwork categories used to determine loan eligibility.
- Preserve the stated categories exactly in requirements and implementation tasks.

**Non-Goals:**
- Define additional artwork fields or validation rules.
- Define workflows for adding, editing, or deleting records unless implementation evidence establishes them.
- Define additional loan eligibility rules beyond the four named categories.

## Decisions

- Model the artwork record with title, artist name, date of creation, medium, barcode number, and artwork category.
- Define loan eligibility from the category value using the four eligible categories: painting, sculpture, drawing, and installation.
- Alternatives considered: storing loan eligibility directly on the artwork record; rejected because the requirement defines eligibility by category, so category is the source of that decision.

## Risks / Trade-offs

- [Unknown implementation technology] → Keep the design technology-neutral until implementation selects a concrete stack.
- [Category data may be inconsistent] → Represent the category as a constrained value set containing only the four named categories, without adding new eligibility categories.

## Migration Plan

No existing implementation or data migration is identified.
