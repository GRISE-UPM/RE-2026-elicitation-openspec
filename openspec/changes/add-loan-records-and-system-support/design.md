# Design

## Context

See proposal.md for the motivation and the three capability specs for required behavior. The repository has no application, data store, integration details, access model, or report definitions. The in-flight `loan-lifecycle` proposal defines loan dates and insurance coverage rules that the record checks should align with.

## Goals / Non-Goals

**Goals:**

- Present loan history and supporting documents together so authorised staff can retrieve the record.
- Check date and insurance information against the relevant loan rules and make inconsistencies visible.
- Keep access limited to the named roles and support concurrent use.
- Define integration boundaries only after the existing systems' capabilities and expected coordination are understood.

**Non-Goals:**

- Assume a direction or format for catalogue, accounting, email, or calendar data exchange.
- Choose a particular authentication provider, integration technology, report format, or usability metric before details are elicited.
- Duplicate loan duration and insurance rules; the record checks should use the lifecycle rules as their source of truth.

## Decisions

- Keep the loan record as the shared point for lifecycle history, attached documents, and reports. The alternative of storing these as unrelated files would make it harder to retrieve a complete loan history.
- Preserve event history and associate documents with the relevant loan and document type. Replacing older information in place was considered, but it would make the requested history incomplete.
- Check insurance dates against departure and return dates, and check loan dates against the applicable duration and extension rules. Reusing the lifecycle rules avoids inconsistent duplicate limits.
- Restrict system entry to the four staff role categories in the spec. The role-to-action permission matrix remains to be defined; assuming identical permissions for every role could expose or prevent actions incorrectly.
- Treat the four external systems as separate integration boundaries. Do not select synchronization, linking, launch, or data exchange until each system's supported interfaces and the intended coordination are confirmed.

## Risks / Trade-offs

- [Integration needs may differ across the catalogue, accounting, email, and calendar] → Confirm the required data, actions, direction, and ownership for each connection before choosing an integration approach.
- [Role membership and permissions may be stale or too broad] → Define a permission matrix and role assignment owner before implementation.
- [Concurrent edits may overwrite one another] → Confirm expected editing behavior and conflict handling before enabling shared edits.
- [Date and insurance checks may disagree with evolving loan rules] → Keep checks tied to the agreed lifecycle rules and verify boundary cases against them.
- [“Easy to use” is subjective without observable criteria] → Agree on representative staff tasks and usability acceptance criteria before evaluating the interface.

## Migration Plan

No existing application or structured loan records are present in the repository, so no migration or rollback sequence can be specified. If historical records or documents must be imported, confirm the source, scope, and ownership before implementation.

## Open Questions

- For each connected system, what information and actions must be coordinated, in which direction, and through which supported interface?
- What actions may each staff role perform, and how are role memberships maintained?
- Can multiple users edit the same loan at once, and what should happen when their edits conflict?
- Which reports are needed, who prepares them, and what formats and information must they contain?
- Which common tasks define an easy-to-use system, and how will usability be assessed?
- Are existing loan records or documents to be imported into the system?
