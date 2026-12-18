# Spec Delta

## ADDED Requirements

### Requirement: Museum courier accompaniment threshold
The system SHALL identify artworks valued strictly above 100,000 euros as requiring accompaniment during transportation by a courier from the museum.

#### Scenario: Artwork exceeds the courier threshold
- **WHEN** an artwork is valued strictly above 100,000 euros
- **THEN** the system SHALL identify that it requires accompaniment by a museum courier during transportation.

### Requirement: Assigned museum courier recording
The system SHALL support recording the museum courier assigned to accompany an artwork during transportation.

#### Scenario: Museum courier assigned
- **WHEN** a museum courier is assigned to accompany an artwork during transportation
- **THEN** the system SHALL allow the assigned courier to be recorded for that artwork's transportation.
