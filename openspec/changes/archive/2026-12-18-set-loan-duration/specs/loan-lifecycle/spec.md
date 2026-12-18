# Spec Delta

## ADDED Requirements

### Requirement: Artwork loans have a maximum duration
The system SHALL set a maximum duration of six months for an artwork loan. This limit is stated separately from the existing extension allowance; whether an extension may result in a total loan period longer than six months remains unresolved.

#### Scenario: Loan duration exceeds six months
- **WHEN** a duration longer than six months is assigned to an artwork loan
- **THEN** the system rejects that duration
