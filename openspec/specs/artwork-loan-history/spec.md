# artwork-loan-history Specification

## Purpose

Preserves a chronological, auditable record of loans and location movements for each artwork.

## Requirements

### Requirement: Artwork loan records

The system SHALL retain information about every loan associated with an artwork, including the borrowing institution and the loan period.

#### Scenario: Artwork loan history is requested

- **WHEN** an authorized museum user views the loan history of an artwork
- **THEN** the system displays all recorded loans associated with that artwork, including the borrowing institution and loan period

### Requirement: Loan event history

The system SHALL retain a chronological history of shipment and return events for every artwork.

#### Scenario: Shipped artwork history is viewed

- **WHEN** a user views an artwork's loan history after a shipment
- **THEN** the system includes the shipment, destination, and effective date in chronological order

#### Scenario: Returned artwork history is viewed

- **WHEN** a user views an artwork's loan history after a return
- **THEN** the system includes the return, receiving location, and effective date in chronological order

### Requirement: Location events are preserved

The system SHALL append location changes instead of overwriting earlier shipment or return events.

#### Scenario: Artwork is moved more than once

- **WHEN** a user records multiple location changes for the artwork
- **THEN** the system retains every event and updates only the separate current location

### Requirement: Loan history lookup

The system SHALL allow an authorized museum user to view the complete loan history of an artwork using its barcode number or record identifier.

#### Scenario: Existing artwork history is requested

- **WHEN** a user selects an artwork with recorded loan events
- **THEN** the system returns every retained loan event for that artwork

#### Scenario: Artwork has no loan events

- **WHEN** a user selects an artwork with no recorded loans
- **THEN** the system reports that no loan history is available
