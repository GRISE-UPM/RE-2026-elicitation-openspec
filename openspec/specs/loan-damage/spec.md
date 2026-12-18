# loan-damage Specification

## Purpose

Records damage suffered by a lent work, checks that the borrower reported it within twenty-four hours, and follows its restoration by the restorer the borrower chose, paid by the borrower's insurer.

## Requirements

### Requirement: Staff record damage reported by the borrower
The system SHALL allow staff of the registrar's office to record a damage report from the borrower for a work of a loan, with a description of the damage, when the borrower discovered it and when the borrower reported it to the museum.

#### Scenario: Recording a damage report
- **WHEN** a member of the registrar's office staff records a damage report for a lent work with its description, the moment of discovery and the moment it reached the museum
- **THEN** the system records the damage report for that work and loan

#### Scenario: Damage report missing a moment
- **WHEN** a member of the registrar's office staff tries to record a damage report without the moment of discovery or without the moment it reached the museum
- **THEN** the system does not record it and says which moment is missing

### Requirement: Damage must be reported within twenty-four hours
The system SHALL mark a damage report as late when it reached the museum more than twenty-four hours after the borrower discovered the damage. A late report SHALL still be recorded.

#### Scenario: Damage reported in time
- **WHEN** staff record a damage report that reached the museum 20 hours after the damage was discovered
- **THEN** the system records the report as reported in time

#### Scenario: Damage reported exactly twenty-four hours later
- **WHEN** staff record a damage report that reached the museum exactly 24 hours after the damage was discovered
- **THEN** the system records the report as reported in time

#### Scenario: Damage reported late
- **WHEN** staff record a damage report that reached the museum 30 hours after the damage was discovered
- **THEN** the system records the report and marks it as late

### Requirement: Damage found on return without a report is marked as not reported
The system SHALL mark as not reported any damage that the conservator finds on a returned work for which the borrower made no damage report.

#### Scenario: Conservator finds unreported damage
- **WHEN** the conservator records damage on a returned work and the loan has no damage report for that work
- **THEN** the system records the damage as not reported by the borrower

#### Scenario: Conservator finds damage already reported
- **WHEN** the conservator records damage on a returned work for which the borrower made a damage report
- **THEN** the system links the inspection to that damage report

### Requirement: The restoration of a damaged work is recorded
The system SHALL allow staff of the registrar's office to record, for each damaged work, the restorer chosen by the borrower and the borrower's insurer that pays for the restoration.

#### Scenario: Recording the restoration
- **WHEN** a member of the registrar's office staff records the restorer chosen by the borrower and the borrower's insurer for a damaged work
- **THEN** the system shows the damage with its restorer and its paying insurer

#### Scenario: Restoration of a work with no damage recorded
- **WHEN** a member of the registrar's office staff tries to record a restoration for a work that has no damage recorded
- **THEN** the system does not record it and says that the work has no damage recorded
