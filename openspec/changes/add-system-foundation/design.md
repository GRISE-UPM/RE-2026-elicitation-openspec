# Design

## Context

The system needs a foundation for internal role assignment, spreadsheet migration, and quality acceptance. The existing loan specifications define operational responsibilities but do not authorize additional permissions. The museum has 3 registrar staff, 4 curators, 1 conservator, and 1 director.

## Goals / Non-Goals

**Goals:**

- Represent the specified internal roles and existing responsibilities.
- Import and reconcile existing artwork and loan spreadsheet data.
- Preserve source records and identify migration failures.
- Record usability, responsiveness, and reliability expectations as testable areas.

**Non-Goals:**

- Invent additional role permissions beyond existing loan responsibilities.
- Create accounts for borrowing institutions or other external users.
- Select numeric usability, performance, or reliability targets.
- Integrate external identity providers or spreadsheet systems.

## Decisions

### Define internal roles only

Assign four role types to the specified staff population: registrar staff, curator, conservator, and director. Registrar operations and the head-of-registrar approval role remain separate where the existing specifications distinguish them.

Alternatives considered:

- Create a separate account for every stated staff count: rejected because role-based access does not require one role definition per person.
- Add administrator or external-borrower roles: rejected because they were not specified.

### Reuse existing responsibility gates

Authorization checks will call or implement the same responsibility boundaries already described by artwork, loan, preparation, and lifecycle capabilities. The foundation will not grant generic extra actions to roles.

Alternatives considered:

- A general permission matrix with broad write access: rejected because it can invent permissions.
- No role checks and rely on staff culture: rejected because role-based access is required.

### Import through validation and reconciliation

Migration will validate source fields, link loans to artworks, prevent duplicate imports, and return accepted, rejected, and unresolved records. A source spreadsheet remains unchanged and rejected rows remain available for reconciliation.

Alternatives considered:

- Directly overwrite existing records: rejected because partial or duplicate migration would be unsafe.
- Silently skip invalid rows: rejected because source data could be lost.

### Keep quality targets in an unresolved state

The design will provide measurable-test hooks for usability, response time, throughput, availability, and recovery, but no numeric requirement will be invented.

Alternatives considered:

- Adopt generic industry values: rejected because the client did not specify them.
- Omit quality measures entirely: rejected because the museum asks for easy, responsive, and reliable behavior.

## Risks / Trade-offs

- **Staff counts may change** → Store role assignments separately from fixed role categories.
- **Spreadsheet schemas vary** → Use a reviewed field mapping and retain unmapped rows for reconciliation.
- **Duplicate migration may create records** → Use an import key or source-row identifier and prevent repeated imports.
- **Quality targets are unknown** → Add open questions and defer acceptance thresholds without inventing values.

## Quality Objectives

The client identified the following quality objectives:

- Usability: museum staff should be able to perform their operational tasks easily.
- Performance: the system should respond quickly to user requests.
- Reliability: the system should support dependable operation and accurate management of artwork and loan records.

These objectives require stakeholder validation before measurable acceptance criteria can be established.

## Open Questions

- What usability target should be used, such as task completion time, error rate, or staff satisfaction?
- What response-time and throughput targets define "responsive" for primary museum workflows?
- What availability target and recovery time objective define "reliable" operation?
- What migration cutoff date and source-spreadsheet owner will be used for reconciliation?
- What exact read, create, update, and approval permissions should be assigned to each museum role?
- Is external system access required for borrowers, committee members, or other participants?
- How should new internal users and changes in staff numbers be managed?

## Migration Plan

Create import validation, role assignments, and reconciliation reporting before enabling staff migration. Back up the source spreadsheets and existing target data. Run a test import, review unresolved rows, correct mappings, then run the final import. Roll back the migration by retaining source data and deactivating imported rows or restoring the pre-migration backup if reconciliation fails.
