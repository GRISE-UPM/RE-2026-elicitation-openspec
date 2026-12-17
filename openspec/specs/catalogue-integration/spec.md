# catalogue-integration Specification

## Purpose

Retrieve artwork information and barcode label information from the existing collections catalogue.

## Requirements

### Requirement: Artwork information retrieval

The system SHALL integrate with the museum’s existing external collections catalogue to retrieve artwork information.

#### Scenario: Retrieve artwork information
- **WHEN** artwork information is requested from the catalogue
- **THEN** the system SHALL retrieve the available artwork information from the catalogue

### Requirement: Barcode label information retrieval

The system SHALL retrieve information about artwork barcode labels from the existing collections catalogue.

#### Scenario: Retrieve barcode label information
- **WHEN** barcode label information for an artwork is requested from the catalogue
- **THEN** the system SHALL retrieve the available label information

#### Scenario: Another artwork
- **WHEN** barcode label information is requested for another artwork in the catalogue
- **THEN** the system SHALL retrieve the available label information for that artwork

