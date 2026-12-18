# transport-management Specification

## Purpose

Support the registrar in coordinating artwork shipments and tracking artwork movements from dispatch through arrival.

## Requirements

### Requirement: Shipment coordination and movement tracking
The system SHALL support the registrar in coordinating artwork shipments and maintaining records of artwork movements.

#### Scenario: Artwork movement recorded
- **WHEN** an artwork movement is recorded
- **THEN** the system SHALL associate the movement with the corresponding artwork and loan.

#### Scenario: Registrar consults artwork movements
- **WHEN** the registrar consults the shipment information for an artwork
- **THEN** the system SHALL provide its recorded movements.

### Requirement: Museum selects an approved fine-art carrier
The system SHALL restrict shipping company selection to the museum's approved fine-art carriers.

#### Scenario: Approved carrier selected
- **WHEN** the museum selects a shipping company from its approved list
- **THEN** the system SHALL allow the carrier to be assigned to the shipment.

#### Scenario: Unapproved carrier selected
- **WHEN** a shipping company is not on the museum's approved list
- **THEN** the system SHALL NOT allow it to be assigned as an approved carrier for the shipment.

### Requirement: Individual artwork crates
The system SHALL support assigning a separate crate to each artwork being transported.

#### Scenario: Individual crates assigned
- **WHEN** multiple artworks are prepared for shipment
- **THEN** the system SHALL require a separate crate assignment for each artwork.

#### Scenario: Crate shared by multiple artworks
- **WHEN** multiple artworks are assigned to the same crate for a shipment
- **THEN** the system SHALL identify the assignment as non-compliant.

### Requirement: Custom climate-controlled crate eligibility
The system SHALL restrict eligibility for custom climate-controlled crates to artworks valued strictly above 200,000 euros.

#### Scenario: Artwork valued above the threshold
- **WHEN** an artwork is valued above 200,000 euros
- **THEN** the system SHALL identify the artwork as eligible for a custom climate-controlled crate.

#### Scenario: Artwork valued at the threshold
- **WHEN** an artwork is valued at exactly 200,000 euros
- **THEN** the system SHALL identify the artwork as ineligible for a custom climate-controlled crate.

#### Scenario: Artwork valued below the threshold
- **WHEN** an artwork is valued below 200,000 euros
- **THEN** the system SHALL identify the artwork as ineligible for a custom climate-controlled crate.

### Requirement: Crate opening upon arrival
Crates SHALL be opened immediately upon arrival. The system SHALL support recording crate arrival and opening events.

#### Scenario: Crate arrives at its destination
- **WHEN** a crate arrives at its destination
- **THEN** the system SHALL support recording its arrival.

#### Scenario: Crate is opened
- **WHEN** a crate is opened upon arrival
- **THEN** the system SHALL support recording its opening in the shipment record.

### Requirement: Museum courier accompaniment threshold
Artworks valued strictly above 100,000 euros SHALL be accompanied during transportation by a courier from the museum. The system SHALL identify artworks subject to this requirement.

#### Scenario: Artwork exceeds the courier threshold
- **WHEN** an artwork is valued above 100,000 euros
- **THEN** the system SHALL identify museum courier accompaniment as mandatory.

#### Scenario: Artwork valued at the threshold
- **WHEN** an artwork is valued at exactly 100,000 euros
- **THEN** the system SHALL identify that the mandatory courier threshold is not exceeded.

#### Scenario: Artwork valued below the threshold
- **WHEN** an artwork is valued below 100,000 euros
- **THEN** the system SHALL identify that the mandatory courier threshold is not exceeded.

### Requirement: Assigned museum courier recording
The system SHALL support recording the museum courier assigned to accompany an artwork during transportation.

#### Scenario: Museum courier assigned
- **WHEN** a museum courier is assigned to accompany an artwork
- **THEN** the system SHALL associate the assigned courier with the corresponding artwork and shipment.

#### Scenario: Required courier not assigned
- **WHEN** an artwork requires museum courier accompaniment
- **AND** no museum courier has been assigned
- **THEN** the system SHALL identify the required courier assignment as missing.
