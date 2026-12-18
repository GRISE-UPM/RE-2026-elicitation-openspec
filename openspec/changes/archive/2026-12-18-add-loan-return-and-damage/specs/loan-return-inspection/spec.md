## ADDED Requirements

### Requirement: Register the return of a work
The system SHALL allow a registrar's office user to register the return of a work, with the date it came back.

#### Scenario: Work returned
- **WHEN** a user registers the return of a work that is on loan
- **THEN** the system records the return date in the history of the loan
- **AND** shows the work as in the museum

### Requirement: Conservator's check against the earlier report
The system SHALL allow the conservator to record, for each returned work, the result of comparing it with the condition report made before it left.

#### Scenario: Work matches the report
- **WHEN** the conservator records that the returned work matches the report
- **THEN** the system stores the result and the date with the loan

#### Scenario: Work differs from the report
- **WHEN** the conservator records that the returned work differs from the report
- **THEN** the system stores the differences and the date with the loan
- **AND** shows the loan as having a possible damage

### Requirement: Damage report within twenty-four hours
The system SHALL record each damage report from the borrower with the date and time it was received, and SHALL show whether it was received within twenty-four hours of the borrower noticing the damage.

#### Scenario: On time
- **WHEN** a damage report is recorded that the borrower made within twenty-four hours of noticing the damage
- **THEN** the system stores it with the loan
- **AND** marks it as on time

#### Scenario: Late
- **WHEN** a damage report is recorded that the borrower made more than twenty-four hours after noticing the damage
- **THEN** the system stores it with the loan
- **AND** marks it as late

### Requirement: Restoration of a damaged work
The system SHALL record who restores a damaged work, as chosen by the borrower, and which insurer pays for it, namely the borrower's insurer.

#### Scenario: Restorer chosen
- **WHEN** a user records the restorer chosen by the borrower for a damaged work
- **THEN** the system stores the restorer and the borrower's insurer in the damage record
