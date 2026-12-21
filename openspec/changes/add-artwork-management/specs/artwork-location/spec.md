# Spec Delta

## Purpose

Keeps the museum's knowledge of each artwork's current location accurate across shipments and returns.

## ADDED Requirements

### Requirement: Current artwork location
The system SHALL show the current location of every recorded artwork.

#### Scenario: Artwork location is requested
- **WHEN** a user opens an artwork record
- **THEN** the system displays the artwork's most recently recorded location

### Requirement: Location update for shipment
The system SHALL allow an authorized museum user to record when an artwork is shipped and where it is going.

#### Scenario: Artwork is shipped
- **WHEN** a user records a shipment with the destination and effective date
- **THEN** the system changes the artwork's current location to the destination

#### Scenario: Shipment lacks destination
- **WHEN** a user submits a shipment update without a destination
- **THEN** the system rejects the update and identifies that the destination is required

### Requirement: Location update for return
The system SHALL allow an authorized museum user to record when an artwork returns and where it is restored.

#### Scenario: Artwork is returned
- **WHEN** a user records a return with the receiving location and effective date
- **THEN** the system changes the artwork's current location to the receiving location
