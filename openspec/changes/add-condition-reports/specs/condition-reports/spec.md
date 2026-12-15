# Spec Delta

## Purpose

Records the condition of loaned artworks before they leave the museum and the conservator's comparison with that record when they come back.

## ADDED Requirements

### Requirement: Condition report before departure
The system SHALL let the registrar record a condition report for the artworks of a loan before they leave the museum.

#### Scenario: Report recorded before shipment
- **GIVEN** a loan is in the step "condition report"
- **WHEN** the condition report is recorded for the loan
- **THEN** the report is kept with the loan and the step "condition report" can be completed

### Requirement: Comparison on return
The system SHALL let the conservator record, when the artworks of a loan come back, the result of comparing them with the condition report made before they left.

#### Scenario: Conservator compares a returned artwork
- **GIVEN** an artwork of a loan has come back
- **WHEN** the conservator opens it
- **THEN** the system shows the condition report made before it left
- **AND** lets the conservator record the result of the comparison
