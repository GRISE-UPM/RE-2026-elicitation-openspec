# Spec Delta

## MODIFIED Requirements

### Requirement: Committee members
The system SHALL let a user be marked as a member of the loans committee, in addition to their role. The committee SHALL be the director, one member of the registrar's office (the head or a staff member) and one curator. The system SHALL refuse a mark that breaks this make-up and say why.

#### Scenario: Curator on the committee
- **GIVEN** a curator marked as a committee member
- **WHEN** the curator signs in
- **THEN** the system treats them as a curator and as a committee member

#### Scenario: Second curator on the committee
- **GIVEN** a committee that already has a curator
- **WHEN** someone tries to mark another curator as a committee member
- **THEN** the system refuses
- **AND** says that the committee has only one curator

#### Scenario: Conservator on the committee
- **GIVEN** a conservator
- **WHEN** someone tries to mark them as a committee member
- **THEN** the system refuses
- **AND** says that the committee is the director, one member of the registrar's office and one curator
