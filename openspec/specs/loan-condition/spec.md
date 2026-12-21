# loan-condition Specification

## Purpose

Keeps a record of each loaned work's condition before it leaves, while it is away and when it comes back.

## Requirements

### Requirement: Condition report before departure
The system SHALL let museum staff record a condition report for a work on an approved loan. The system SHALL NOT let the work leave until it has a condition report for that loan.

#### Scenario: Work with a condition report leaves
- **GIVEN** a work on an approved loan with a condition report
- **WHEN** staff record that the work leaves the museum
- **THEN** the system records the work as out on loan

#### Scenario: Work without a condition report
- **GIVEN** a work on an approved loan with no condition report
- **WHEN** staff try to record that the work leaves the museum
- **THEN** the system refuses
- **AND** says that a condition report is needed first

### Requirement: Damage reported within twenty-four hours
The system SHALL let registrar's office staff record a damage report from a borrower about a work it has on loan, with the time the borrower found the damage and the time the report arrived. The system SHALL record every damage report. It SHALL mark a report as late when it arrived more than twenty-four hours after the damage was found.

#### Scenario: Damage reported in time
- **GIVEN** a work out on loan, damaged and found damaged at 10:00
- **WHEN** staff record the borrower's report, which arrived at 18:00 the same day
- **THEN** the system records the damage report on time

#### Scenario: Damage reported late
- **GIVEN** a work out on loan, found damaged at 10:00 on Monday
- **WHEN** staff record the borrower's report, which arrived at 11:00 on Tuesday
- **THEN** the system records the damage report
- **AND** marks it as late

### Requirement: Conservator checks a returned work
The system SHALL let the conservator compare a returned work with its condition report from before departure, and record whether its condition has changed.

#### Scenario: No change found
- **GIVEN** a returned work and its condition report from before departure
- **WHEN** the conservator records that its condition has not changed
- **THEN** the system records the check with no change

#### Scenario: New damage found
- **GIVEN** a returned work and its condition report from before departure
- **WHEN** the conservator records damage that the report does not show
- **THEN** the system records the check with the new damage

### Requirement: Conservator restores damaged works
The system SHALL let only the museum's conservator record that a damaged work has been restored, with the date. It SHALL refuse anyone else and say why.

#### Scenario: Conservator records a restoration
- **GIVEN** a damaged work
- **WHEN** the conservator records that it was restored on 10 July
- **THEN** the system records the restoration

#### Scenario: Someone else tries to record a restoration
- **GIVEN** a damaged work
- **WHEN** a curator tries to record that it has been restored
- **THEN** the system refuses
- **AND** says that only the conservator records restorations
