## ADDED Requirements

### Requirement: Late return fee
The system SHALL calculate a fee of one hundred euros for each day a work is returned after the loan's current return date.

#### Scenario: Returned on time
- **WHEN** a work is returned on or before its return date
- **THEN** the system calculates a fee of zero euros

#### Scenario: Returned three days late
- **WHEN** a work is returned three days after its return date
- **THEN** the system calculates a fee of three hundred euros
- **AND** stores it with the loan

#### Scenario: Extended loan
- **WHEN** a loan has an approved extension and the work is returned after the extended return date
- **THEN** the system counts the days from the extended return date
