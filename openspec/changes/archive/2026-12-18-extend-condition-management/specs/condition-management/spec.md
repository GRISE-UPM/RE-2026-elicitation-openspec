# Spec Delta

## ADDED Requirements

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
