# loan-reports Specification

## Purpose

Gives the registrar's office counts of the museum's loaned works: how many are out, how many are overdue and how many have come back.

## Requirements

### Requirement: Works out on loan
The system SHALL show every signed-in user how many works are out on loan today: works that have left the museum and have not come back.

#### Scenario: Three works out
- **GIVEN** three works that have left and not come back, and one work that has come back
- **WHEN** a user opens the reports
- **THEN** the system shows 3 works out on loan

### Requirement: Overdue works
The system SHALL show how many works are overdue: works still out on loan after their loan's current return date. An extended loan SHALL use its new return date.

#### Scenario: Work past its return date
- **GIVEN** a work out on loan whose return date was 1 June
- **WHEN** a user opens the reports on 2 June
- **THEN** the system counts the work as overdue

#### Scenario: Work due today
- **GIVEN** a work out on loan whose return date is 1 June
- **WHEN** a user opens the reports on 1 June
- **THEN** the system does not count the work as overdue

#### Scenario: Extended loan
- **GIVEN** a work out on loan whose return date moved from 1 June to 1 August by an extension
- **WHEN** a user opens the reports on 2 June
- **THEN** the system does not count the work as overdue

### Requirement: Returned works
The system SHALL show how many works have been returned from loans since the system started.

#### Scenario: Two returns
- **GIVEN** one work returned in 2025 and another returned in 2026
- **WHEN** a user opens the reports
- **THEN** the system shows 2 works returned
