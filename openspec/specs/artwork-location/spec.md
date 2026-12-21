# artwork-location Specification

## Purpose

Keeps the museum's knowledge of each artwork's current location accurate across shipments and returns.

## Requirements

### Requirement: Current artwork location

The system SHALL show the current location of every recorded artwork.

#### Scenario: Artwork location is requested

- **WHEN** a user opens an artwork record
- **THEN** the system displays the most recently recorded location or in-transit status

### Requirement: Location update for shipment

The system SHALL allow an authorized museum user to record when an artwork is shipped and where it is going.

#### Scenario: Artwork is shipped

- **WHEN** a user records a shipment with the destination and effective date
- **THEN** the system records the artwork as in transit and retains the intended destination

#### Scenario: Shipment lacks destination

- **WHEN** a user submits a shipment update without a destination
- **THEN** the system rejects the update and identifies that the destination is required

### Requirement: Arrival location update

The system SHALL allow an authorized museum user to record the arrival of an artwork at its destination.

#### Scenario: Artwork arrives at the borrowing institution

- **WHEN** an authorized user records the arrival of an artwork
- **THEN** the system updates the artwork's current location to the confirmed destination

### Requirement: Location update for return

The system SHALL allow an authorized museum user to record when an artwork returns and its receiving location.

#### Scenario: Artwork is returned

- **WHEN** a user records a return with the receiving location and effective date
- **THEN** the system changes the artwork's current location to the receiving location
