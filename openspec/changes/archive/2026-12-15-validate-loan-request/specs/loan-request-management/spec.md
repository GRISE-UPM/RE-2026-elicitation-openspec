# Spec Delta

## ADDED Requirements

### Requirement: Validate loan request deadline

The system SHALL validate that a loan request arrives at least 30 days before the exhibition opening date.

#### Scenario: Request arrives at least 30 days before opening

- **WHEN** a loan request is received exactly 30 days before the exhibition opening date
- **THEN** the system SHALL accept the loan request for deadline validation

#### Scenario: Request arrives less than 30 days before opening

- **WHEN** a loan request is received fewer than 30 days before the exhibition opening date
- **THEN** the system SHALL determine that the loan request does not meet the deadline validation

### Requirement: Validate borrower eligibility

The system SHALL validate that the borrower is a museum, foundation, or public institution.

#### Scenario: Borrower is an eligible organization

- **WHEN** the borrower is identified as a museum, foundation, or public institution
- **THEN** the system SHALL accept the borrower for eligibility validation

#### Scenario: Borrower is not an eligible organization

- **WHEN** the borrower is not identified as a museum, foundation, or public institution
- **THEN** the system SHALL determine that the borrower does not meet the eligibility validation
