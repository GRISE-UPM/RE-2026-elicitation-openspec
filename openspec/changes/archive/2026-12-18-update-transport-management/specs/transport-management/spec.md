# Spec Delta


## ADDED Requirements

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
