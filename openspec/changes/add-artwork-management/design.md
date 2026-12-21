# Design

## Context

This is a greenfield museum management change. See `proposal.md` for the business motivation and `specs/` for the required artwork, location, and loan-history behavior. No existing implementation or data model is present.

## Goals / Non-Goals

**Goals:**
- Persist uniquely identified artwork records.
- Make the current location directly available to staff.
- Preserve shipment and return events as append-only history.
- Keep location updates atomic with history creation.

**Non-Goals:**
- Loan agreement workflow and contract management.
- External museum directory integration.
- Physical barcode printing or scanning hardware.

## Decisions

### Store artwork and movement data in separate persistent entities
Each artwork record will hold its barcode, title, artist, acquisition date, and current location. Each shipment or return will create a movement event linked to the artwork.

Alternatives considered:
- Store only a textual current location: rejected because it would lose loan history.
- Store the complete history only and derive the location: rejected because staff needs a fast, explicit current-location view.

### Add movements through one atomic operation
Recording a shipment or return will create the movement event and update the artwork's current location in the same successful transaction. A failed update will leave both values unchanged.

Alternatives considered:
- Update the location first and append history later: rejected because partial failures could create inaccurate records.
- Require a separate history-creation command: rejected because it would allow the current location and history to diverge.

### Use immutable, timestamped movement events
Movement events will retain event type, destination or receiving location, effective date, and creation metadata. Once appended, events will not be modified or deleted through normal user workflows.

Alternatives considered:
- Editable event records: rejected because it weakens the audit history.
- Text-only log entries: rejected because structured fields are needed for lookup and chronological views.

## Risks / Trade-offs

- **Concurrent location updates** → Serialize updates for the same artwork or use a concurrency guard so the latest event and current location remain consistent.
- **Initial location is unspecified for newly registered artwork** → Define a valid default location or require it during creation; this implementation detail may be completed during application development.
- **Acquisition date format ambiguity** → Store and display dates with an explicit museum-defined date format.
- **Authorized-user rules are not yet defined** → The design assumes existing authentication and authorization infrastructure will provide museum-user permissions.

## Migration Plan

Create the artwork and movement-event persistence structures when the feature is deployed. The repository is greenfield, so no existing artwork data migration is required. Deploy the data structures before enabling the user workflows.
