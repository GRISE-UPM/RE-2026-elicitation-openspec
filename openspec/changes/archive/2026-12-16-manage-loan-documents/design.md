# Design

## Context

See proposal.md for the motivation and specs/loan-documents/spec.md for the behavior contract. The repository contains requirements artifacts but no application implementation, storage technology, or established document model.

## Goals / Non-Goals

**Goals:**
- Keep each loan's documents retrievable through their association with that loan.
- Represent facility reports as loan-associated material without assuming an unconfirmed report format or workflow.

**Non-Goals:**
- Select a database, file/object store, API, or user interface.
- Define document permissions, retention, versioning, or report authorship and timing.

## Decisions

- **Use loan-associated document records rather than embedding document content in a loan record.** This supports multiple materials of different kinds for a loan and aligns with the required retrieval behavior. A single combined file would make individual materials harder to manage; an unassociated document collection would not meet the loan-scoped retrieval contract.
- **Keep facility reports as documents, not a newly invented structured inspection form.** The requirement identifies the report and its climate-control and security subjects, but does not define fields, scoring, or validation. A structured facility model could be considered if a later interview establishes those needs.
- **Keep persistence technology-independent.** No application stack exists in this repository, so choosing a specific storage service would be unsupported. Implementation should select storage compatible with the eventual application while preserving the loan association and retrieval behavior.

## Risks / Trade-offs

- [Storage infrastructure and access controls are not established] → Choose and review them for the eventual application before implementation; this design does not grant access to any user category.
- [Facility-report format and lifecycle are unspecified] → Store and retrieve the report without imposing unelicited fields, author, or timing.
