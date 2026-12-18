# Spec Delta

## ADDED Requirements

### Requirement: Borrower arrival condition report
When an artwork arrives at the borrowing institution, the borrower SHALL prepare a condition report containing photographs. The system SHALL support recording this report.

#### Scenario: Borrower prepares report upon artwork arrival
- **WHEN** an artwork arrives at the borrowing institution
- **THEN** the borrower prepares a condition report containing photographs, and the system supports recording it.

## MODIFIED Requirements

### Requirement: Return condition comparison
The system SHALL support the conservator in comparing an artwork's condition upon return with the condition report prepared before the artwork's departure from the museum.

#### Scenario: Artwork condition inspected upon return
- **WHEN** the conservator inspects a returned artwork
- **THEN** the system SHALL provide access to the condition report prepared before departure and allow the conservator to record the comparison results.
