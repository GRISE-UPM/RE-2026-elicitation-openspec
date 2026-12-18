# Spec Delta


## ADDED Requirements

### Requirement: Borrower arrival condition report

The borrower SHALL prepare a condition report containing photographs when an artwork arrives at the borrowing institution. The system SHALL support recording this report and its photographs.

#### Scenario: Borrower prepares report upon artwork arrival

- **WHEN** the borrower prepares a condition report upon arrival of an artwork
- **THEN** the system SHALL allow the report and its photographs to be recorded and associated with the corresponding artwork and loan.

## MODIFIED Requirements

### Requirement: Return condition comparison

The system SHALL support the conservator in comparing an artwork's condition upon return with the condition report prepared before the artwork's departure from the museum.

#### Scenario: Artwork condition inspected upon return

- **WHEN** the conservator inspects a returned artwork
- **THEN** the system SHALL provide access to the pre-departure condition report and allow the conservator to record the comparison results.
