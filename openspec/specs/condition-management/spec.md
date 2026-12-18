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

The borrower’s insurer SHALL pay for restoration of damage covered by the loan insurance.

#### Scenario: Restoration payment responsibility
- **WHEN** restoration is required for damage covered by loan insurance
- **THEN** the borrower’s insurer SHALL pay for the restoration

#### Scenario: Excluded damage
- **WHEN** the damage consists of wear and tear or gradual deterioration excluded from coverage
- **THEN** the insurer payment obligation for covered damage SHALL NOT be applied to that damage

### Requirement: Arrival condition report

The system SHALL support recording the borrower's arrival condition report, with photographs, associated with the relevant artwork loan.

#### Scenario: Arrival report is recorded
- **WHEN** the borrower prepares a condition report with photographs when the artwork arrives at the borrowing institution
- **THEN** the system SHALL support retaining the report and its photographs with the relevant artwork loan

#### Scenario: Staff consult arrival report
- **WHEN** staff consult the recorded arrival report for an artwork loan
- **THEN** the system SHALL make the report and its photographs available

### Requirement: Return resting period

An artwork SHALL rest for forty-eight hours after returning from a loan before being displayed again. The system SHALL support identifying whether this interval has elapsed.

#### Scenario: Less than forty-eight hours since return
- **WHEN** fewer than forty-eight hours have elapsed since the artwork returned
- **THEN** the system SHALL identify that the resting-period requirement has not been met

#### Scenario: At least forty-eight hours since return
- **WHEN** at least forty-eight hours have elapsed since the artwork returned
- **THEN** the system SHALL identify that the resting-period requirement has been met

### Requirement: Lost artwork replacement

The borrower SHALL provide an equivalent artwork when a loaned artwork is lost. The system SHALL support recording that a work is lost and the associated replacement obligation.

#### Scenario: Artwork is lost
- **WHEN** a loaned artwork is reported lost
- **THEN** the system SHALL support recording the loss and the borrower's obligation to provide an equivalent artwork

#### Scenario: Replacement provided
- **WHEN** the borrower provides an equivalent replacement
- **THEN** the system SHALL support recording the replacement against the loss

### Requirement: Barcode label condition check

The system SHALL support recording the result of the registrar's physical check of an artwork's barcode label condition when processing a loan request.

#### Scenario: Label is undamaged
- **WHEN** the registrar checks the barcode label and finds it undamaged
- **THEN** the system SHALL support recording that result

#### Scenario: Label is damaged
- **WHEN** the registrar finds a damaged barcode label during the check
- **THEN** the system SHALL support recording that damage to the label
