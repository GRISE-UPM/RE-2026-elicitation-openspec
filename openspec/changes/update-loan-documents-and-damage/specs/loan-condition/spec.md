# Spec Delta

## ADDED Requirements

### Requirement: Damaged works await restoration
The system SHALL show a work as awaiting restoration once damage to it is recorded, either by a borrower's damage report or by the conservator's check on return. The work SHALL stay awaiting restoration until the conservator records that it has been restored.

#### Scenario: Borrower reports damage
- **GIVEN** a work out on loan
- **WHEN** staff record the borrower's damage report
- **THEN** the system shows the work as awaiting restoration

#### Scenario: Conservator finds new damage on return
- **GIVEN** a returned work
- **WHEN** the conservator records damage that the condition report does not show
- **THEN** the system shows the work as awaiting restoration

### Requirement: Conservator restores damaged works
The system SHALL let only the museum's conservator record that a work awaiting restoration has been restored, with the date and a description of the work done. It SHALL refuse anyone else and say why.

#### Scenario: Conservator records a restoration
- **GIVEN** a work awaiting restoration
- **WHEN** the conservator records that it was restored on 10 July, with a description
- **THEN** the system records the restoration
- **AND** no longer shows the work as awaiting restoration

#### Scenario: Someone else tries to record a restoration
- **GIVEN** a work awaiting restoration
- **WHEN** a curator tries to record that it has been restored
- **THEN** the system refuses
- **AND** says that only the conservator records restorations
