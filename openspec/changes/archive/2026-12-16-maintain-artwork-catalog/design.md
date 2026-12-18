# Design

## Context

See proposal.md for the motivation and specs/artwork-catalog/spec.md for the behavior contract. The repository has no application code or established data-storage architecture.

## Goals / Non-Goals

**Goals:**
- Keep one catalog record per artwork with the specified descriptive details.
- Make the catalog record the basis for determining whether an artwork can be approved for loan.

**Non-Goals:**
- Select a database, framework, or API design before the project establishes its implementation platform.
- Define barcode uniqueness, artwork availability, or loan-request lifecycle behavior beyond the approval prerequisite in the spec.

## Decisions

- Treat an artwork catalog record as a distinct logical entity and have loan approval refer to that record, rather than copying catalog details into each loan. This keeps artwork details centralized; embedding them in loans was considered but would duplicate information. The specific persistence mechanism remains open because the repository defines no application architecture.
- Enforce the catalog-record prerequisite at the point where a loan is approved. Checking only when a request is submitted would not satisfy the stated requirement if catalog state changes before approval.
- Store the barcode number as a catalog field without imposing uniqueness; the interview did not establish that rule.

## Risks / Trade-offs

- The absence of an existing implementation means persistence and integration details cannot yet be aligned with established project patterns. Keep the logical model and approval rule independent of a particular storage technology.
- Barcode uniqueness is unspecified. Do not reject duplicate values unless a later requirement establishes that constraint.

## Migration Plan

No migration is identified because the repository contains no existing application or artwork data.
