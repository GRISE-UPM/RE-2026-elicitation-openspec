# loan-tracking Specification

## Purpose

Enables museum staff to track artwork loan status and consult current artwork location and expected return date information.

## Requirements

### Requirement: Track artwork loan status

The system SHALL allow museum staff to track the status of an artwork loan across request, approval, insurance, loan agreement, condition report, shipment, and return.

#### Scenario: Museum staff consults loan status

- **WHEN** museum staff selects an artwork loan
- **THEN** the system SHALL provide the current status of that artwork loan

### Requirement: Consult artwork location

The system SHALL allow museum staff to consult the current location of a loaned artwork.

#### Scenario: Museum staff consults loaned artwork location

- **WHEN** museum staff selects an artwork loan
- **THEN** the system SHALL provide the current location of the loaned artwork

### Requirement: Consult expected artwork return date

The system SHALL allow museum staff to view the expected return date for a loaned artwork.

#### Scenario: Museum staff consults expected return date

- **WHEN** museum staff selects an artwork loan
- **THEN** the system SHALL provide the expected return date for the loaned artwork
