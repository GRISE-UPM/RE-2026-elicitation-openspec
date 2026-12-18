# Spec Delta


## ADDED Requirements

### Requirement: Borrower facility report

The borrower SHALL provide a facility report demonstrating that its exhibition rooms have climate control and security. The system SHALL support recording the facility report.

#### Scenario: Borrower provides a facility report

- **WHEN** a borrower provides a facility report demonstrating climate control and security in its exhibition rooms
- **THEN** the system SHALL allow the report to be recorded and associated with the corresponding borrower and loan request.

#### Scenario: Facility report is missing

- **WHEN** a loan request has no associated facility report
- **THEN** the system SHALL identify that the required facility report is missing.

