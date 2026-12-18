# Spec Delta

## ADDED Requirements

### Requirement: Arrival condition report

The system SHALL support recording a condition report prepared by the borrower on arrival, including photographs.

#### Scenario: Borrower prepares report at arrival
- **WHEN** an artwork arrives at the borrowing institution and the borrower prepares its condition report with photographs
- **THEN** the system SHALL support recording the report and photographs

### Requirement: Return resting period

An artwork SHALL rest for forty-eight hours after return before it goes on display again.

#### Scenario: Artwork returns
- **WHEN** an artwork returns from a loan
- **THEN** it SHALL rest for forty-eight hours before being displayed

### Requirement: Lost artwork replacement

The borrower SHALL provide an equivalent artwork when a loaned work is lost.

#### Scenario: Artwork is lost
- **WHEN** a loaned artwork is lost
- **THEN** the borrower SHALL provide an equivalent artwork

### Requirement: Barcode label condition check

The system SHALL support recording the condition of an artwork's barcode label when processing a loan request.

#### Scenario: Label checked
- **WHEN** a registrar checks the label on a requested artwork
- **THEN** the system SHALL support recording the result
