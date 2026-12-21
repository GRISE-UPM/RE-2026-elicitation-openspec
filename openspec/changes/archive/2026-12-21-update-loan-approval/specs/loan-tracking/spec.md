# Spec Delta

## MODIFIED Requirements

### Requirement: Current state of each loan
The system SHALL show each loan's current state: pending a decision, approved, rejected, out on loan or returned. A loan SHALL be approved once every approval it needs is given. A loan SHALL be out on loan once any of its works has left, and returned once all of them are back.

#### Scenario: Approved loan
- **GIVEN** a loan request that has every approval it needs
- **AND** none of its works has left
- **WHEN** a user looks at the loan
- **THEN** the system shows it as approved

#### Scenario: Approved by the head only
- **GIVEN** a loan request the head of the registrar's office has approved
- **AND** the committee has not yet decided
- **WHEN** a user looks at the loan
- **THEN** the system shows it as pending a decision

#### Scenario: One of two works has left
- **GIVEN** an approved loan of two works
- **AND** one work has left the museum
- **WHEN** a user looks at the loan
- **THEN** the system shows it as out on loan

#### Scenario: All works are back
- **GIVEN** a loan whose two works have both come back
- **WHEN** a user looks at the loan
- **THEN** the system shows it as returned
