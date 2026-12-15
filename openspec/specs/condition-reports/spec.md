# condition-reports Specification

## Purpose

Records the condition of loaned artworks before they leave the museum and the conservator's comparison with that record when they come back.

## Requirements

### Requirement: Condition report before departure
The system SHALL keep one condition report for each artwork of a loan, recorded before the artwork leaves the museum.

#### Scenario: Report recorded before shipment
- **GIVEN** a loan is in the step "condition report"
- **WHEN** a condition report has been recorded for every artwork of the loan
- **THEN** the reports are kept with the loan and the step "condition report" can be completed

#### Scenario: Missing report
- **GIVEN** a loan of two artworks has a condition report for only one of them
- **WHEN** the registrar tries to complete the step "condition report"
- **THEN** the system refuses and names the artwork without a report

### Requirement: Comparison on return
The system SHALL let the conservator record, when the artworks of a loan come back, the result of comparing them with the condition report made before they left.

#### Scenario: Conservator compares a returned artwork
- **GIVEN** an artwork of a loan has come back
- **WHEN** the conservator opens it
- **THEN** the system shows the condition report made before it left
- **AND** lets the conservator record the result of the comparison
