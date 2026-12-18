## ADDED Requirements

### Requirement: Insurance exemption for low-value works
The system SHALL allow a loan of a work worth less than 10000 euros to proceed without insurance.

#### Scenario: Work worth 8000 euros
- **WHEN** a loan includes a work worth 8000 euros
- **THEN** the loan may proceed without insurance

#### Scenario: Work worth 20000 euros
- **WHEN** a loan includes a work worth 20000 euros
- **THEN** the loan requires insurance

### Requirement: Insurance coverage period
The system SHALL record that insurance cover runs from the moment the work leaves the museum gallery until it is back on its wall.

#### Scenario: Work in transit
- **WHEN** a work is being shipped to or from the borrower
- **THEN** it is covered by the insurance