# Design

## Context

This is a greenfield museum management change covering digital artwork records, location tracking, and loan history. Existing museum records are maintained using paper files and spreadsheets.

## Goals / Non-Goals

**Goals:**

- Maintain digital artwork records and their identifying information.
- Make the latest recorded artwork location available to authorized users.
- Distinguish artwork in transit from artwork confirmed to have arrived.
- Preserve loan records and movement history.
- Keep location updates consistent with movement history.

**Non-Goals:**

- Loan approval and agreement workflows.
- Insurance and transportation arrangements.
- Physical barcode printing or scanning hardware.
- Implementation of spreadsheet migration within this change.

## Decisions

### Separate artwork, loan, and movement records

Artwork records will contain the barcode number, title, artist, acquisition date, and current location or movement status.

Loan records will retain the borrowing institution and loan period. Movement events will be associated with the relevant artwork and loan.

Internal record identifiers will distinguish individual artwork records without assuming barcode uniqueness.

### Record location changes consistently

Shipment events will record the in-transit status and intended destination. Arrival events will update the location to the confirmed destination. Return events will record the receiving location.

Location updates and corresponding movement events should be stored atomically.

### Preserve historical information

Movement events will retain their event type, relevant location, and effective date. Recording a new movement will not overwrite previous loan or movement records.

## Risks / Trade-offs

- Concurrent location updates may cause inconsistent records.
- Initial artwork locations may be unknown.
- Existing spreadsheet records may contain incomplete or duplicate data.
- Detailed role permissions have not yet been established.

## Migration Plan

This change establishes the structures required for artwork and movement records.

Migration of existing artwork and loan records from spreadsheets will be addressed in a separate change.

## Open Questions

- Are artwork barcode numbers guaranteed to be unique across the museum's entire collection?
- What initial location should be recorded when an artwork is registered?
- Which museum roles are authorized to create and modify artwork records?
- Who records and confirms artwork arrival at the borrowing institution?
- How should incorrect historical movement records be corrected?
