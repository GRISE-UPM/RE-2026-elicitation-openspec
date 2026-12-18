# loan-insurance Specification

## Purpose
Tracks the insured value and museum insurance coverage associated with artwork loans, including the insurer's payment of the insured value if an artwork is lost.

## Requirements

### Requirement: The system records the insured value supplied by the borrower
The system SHALL record the insured value supplied by the borrower for an artwork loan.

#### Scenario: Insured value is provided
- **WHEN** the borrower provides an insured value for an artwork loan
- **THEN** the system stores that value with the loan

#### Scenario: Insured value is missing
- **WHEN** an insured value is required for an artwork loan and none is provided
- **THEN** the system does not complete the insurance setup

### Requirement: The system records the museum's insurance coverage period
The system SHALL record the museum's insurance coverage from the time the artwork leaves the museum until it returns to the museum.

#### Scenario: Coverage starts when the artwork leaves the museum
- **WHEN** the artwork is recorded as leaving the museum
- **THEN** the system records the start of the museum's insurance coverage period

#### Scenario: Coverage ends when the artwork returns to the museum
- **WHEN** the artwork is recorded as returning to the museum
- **THEN** the system records the end of the museum's insurance coverage period

### Requirement: The system records insurer payment of the insured value for a lost artwork
The system SHALL record that the insurer pays the insured value if an artwork is lost.

#### Scenario: Lost artwork triggers the insured-value outcome
- **WHEN** an artwork is recorded as lost
- **THEN** the system records that the insurer pays the insured value
