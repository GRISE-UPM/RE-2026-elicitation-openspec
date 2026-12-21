# loan-tracking Specification

## Purpose

Lets the registrar's office see, at any time, the state of each loan and where each work is.

## Requirements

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

### Requirement: Where each work is
The system SHALL show where each work is: at the museum, or out on loan at a named borrower.

#### Scenario: Work out on loan
- **GIVEN** a work that has left the museum on a loan to the City Museum
- **WHEN** a user looks at the work
- **THEN** the system shows it as out on loan at the City Museum

#### Scenario: Work back at the museum
- **GIVEN** a work that has come back from a loan
- **WHEN** a user looks at the work
- **THEN** the system shows it as at the museum
