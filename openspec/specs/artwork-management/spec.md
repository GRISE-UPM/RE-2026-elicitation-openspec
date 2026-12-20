# artwork-management Specification

## Purpose

Enables museum staff to identify artworks by barcode number and consult the location of each artwork.

## Requirements

### Requirement: Identify artwork by barcode number

The system SHALL identify an artwork using its barcode number.

#### Scenario: Museum staff identifies an artwork by barcode

- **WHEN** museum staff provides the barcode number of an artwork involved in a loan
- **THEN** the system SHALL identify the corresponding artwork

### Requirement: Consult artwork location

The system SHALL allow museum staff to consult the location of each artwork.

#### Scenario: Museum staff consults an artwork location

- **WHEN** museum staff identifies an artwork
- **THEN** the system SHALL provide the artwork's location
