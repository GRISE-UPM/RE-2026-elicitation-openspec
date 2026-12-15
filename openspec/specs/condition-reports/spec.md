# condition-reports Specification

## Purpose

Document the condition of a work when it leaves, when it arrives at the borrower and when it comes back, so that damage is detected and reported in time.

## Requirements

### Requirement: Departure condition report

The system SHALL require a condition report written by the museum before a work leaves.

#### Scenario: Report exists

- **GIVEN** a condition report written by the museum
- **WHEN** the registrar's office records the departure of the work
- **THEN** the system does not block the departure for lack of a report

#### Scenario: Report missing

- **WHEN** the registrar's office tries to record the departure without a condition report
- **THEN** the system does not allow the departure

### Requirement: Arrival condition report

The system SHALL record a condition report with photographs written by the borrower when the work arrives.

#### Scenario: Complete report

- **WHEN** the borrower's report is submitted with photographs
- **THEN** the system adds it to the loan

#### Scenario: No photographs

- **WHEN** the borrower's report is submitted without photographs
- **THEN** the system does not accept it
- **AND** it asks for the photographs

### Requirement: Damage notice

The borrower MUST report any damage within 24 hours of noticing it, and the system SHALL record when the damage was noticed and when it was reported.

#### Scenario: Reported in time

- **WHEN** damage is reported 24 hours or less after it was noticed
- **THEN** the system records the notice as made in time

#### Scenario: Reported late

- **WHEN** damage is reported more than 24 hours after it was noticed
- **THEN** the system records the notice as late

### Requirement: Check on return

When a work comes back, the system SHALL give the conservator the museum's departure report and SHALL record the result of the comparison.

#### Scenario: No differences

- **WHEN** the conservator finds the work as described in the departure report
- **THEN** the system records that the condition has not changed

#### Scenario: Differences found

- **WHEN** the conservator finds differences from the departure report
- **THEN** the system records them in the loan
