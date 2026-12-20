# artwork-condition Specification

## Purpose

Enables the museum conservator to report artwork condition and museum staff to consult the recorded condition information.

## Requirements

### Requirement: Report artwork condition

The system SHALL allow the museum conservator to report the condition of an artwork.

#### Scenario: Museum conservator reports artwork condition

- **WHEN** the museum conservator submits a condition report for an artwork
- **THEN** the system SHALL record the reported condition information for that artwork

### Requirement: Consult artwork condition information

The system SHALL allow museum staff to consult the condition information recorded for an artwork.

#### Scenario: Museum staff consults artwork condition

- **WHEN** museum staff selects an artwork
- **THEN** the system SHALL provide the recorded condition information for that artwork
