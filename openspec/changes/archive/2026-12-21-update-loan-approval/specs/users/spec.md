# Spec Delta

## MODIFIED Requirements

### Requirement: Committee members
The system SHALL let a user be marked as a member of the loans committee, in addition to their role. The committee SHALL be the director, one member of the registrar's office (the head or a staff member) and one curator.

#### Scenario: Curator on the committee
- **GIVEN** a curator marked as a committee member
- **WHEN** the curator signs in
- **THEN** the system treats them as a curator and as a committee member
