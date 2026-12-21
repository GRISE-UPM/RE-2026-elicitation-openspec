# Spec Delta

## ADDED Requirements

### Requirement: Conservator restores damaged works
The system SHALL let only the museum's conservator record that a damaged work has been restored, with the date. It SHALL refuse anyone else and say why.

#### Scenario: Conservator records a restoration
- **GIVEN** a damaged work
- **WHEN** the conservator records that it was restored on 10 July
- **THEN** the system records the restoration

#### Scenario: Someone else tries to record a restoration
- **GIVEN** a damaged work
- **WHEN** a curator tries to record that it has been restored
- **THEN** the system refuses
- **AND** says that only the conservator records restorations
