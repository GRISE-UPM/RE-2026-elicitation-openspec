# condition-management Specification

## Purpose

Support condition reporting and comparison for loaned artworks and recording of damage.

## Requirements

### Requirement: Departure condition report

The system SHALL support recording the condition report prepared by the conservator before an artwork departs.

#### Scenario: Report before departure
- **WHEN** the conservator prepares a condition report before departure
- **THEN** the system SHALL support recording that report

### Requirement: Return condition comparison

The system SHALL support the conservator in comparing an artwork’s condition upon return with its original condition report.

#### Scenario: Artwork returns
- **WHEN** the artwork returns
- **THEN** the system SHALL make the original report available for comparison with its condition

### Requirement: Damage reports

The system SHALL support recording damage reported during an artwork loan.

#### Scenario: Damage reported
- **WHEN** damage is reported during a loan
- **THEN** the system SHALL support recording the reported damage

#### Scenario: Report remains associated with the loan
- **WHEN** damage is recorded for an artwork during a loan
- **THEN** the recorded damage SHALL be associated with that loan

### Requirement: Borrower damage reporting

The borrower SHALL report damage within twenty-four hours.

#### Scenario: Damage reporting obligation
- **WHEN** damage occurs during a loan
- **THEN** the borrower SHALL report the damage within twenty-four hours

### Requirement: Restoration payment

The borrower’s insurer SHALL pay for restoration of loan damage.

#### Scenario: Restoration payment responsibility
- **WHEN** restoration is required for damage during the loan
- **THEN** the borrower’s insurer SHALL pay for the restoration

