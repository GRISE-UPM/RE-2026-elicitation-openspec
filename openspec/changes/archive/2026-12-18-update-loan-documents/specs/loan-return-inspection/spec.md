## MODIFIED Requirements

### Requirement: Conservator's check against the earlier report
The system SHALL allow the conservator to record, for each returned work, the result of comparing it with the reference condition report of the loan.

#### Scenario: Work matches the report
- **WHEN** the conservator records that the returned work matches the reference report
- **THEN** the system stores the result and the date with the loan

#### Scenario: Work differs from the report
- **WHEN** the conservator records that the returned work differs from the reference report
- **THEN** the system stores the differences and the date with the loan
- **AND** shows the loan as having a possible damage
