# Spec Delta

## Purpose

Defines how the museum creates and maintains digital records that uniquely identify each artwork.

## ADDED Requirements

### Requirement: Artwork record creation
The system SHALL allow an authorized museum user to create an artwork record with a barcode number, title, artist, and acquisition date.

#### Scenario: Complete artwork record is created
- **WHEN** a user submits a record containing all required fields
- **THEN** the system stores the artwork and makes it available for lookup

#### Scenario: Required artwork field is missing
- **WHEN** a user submits an artwork record with a missing required field
- **THEN** the system rejects the record and identifies the missing field

### Requirement: Unique artwork barcode
The system SHALL require each artwork barcode number to be unique.

#### Scenario: Barcode is already assigned
- **WHEN** a user submits a barcode that belongs to an existing artwork
- **THEN** the system rejects the new record and identifies the duplicate barcode

### Requirement: Artwork record lookup
The system SHALL allow users to retrieve an artwork record by barcode number or by available record search fields.

#### Scenario: Known barcode is used
- **WHEN** a user searches with an existing barcode number
- **THEN** the system returns the matching artwork record

#### Scenario: Unknown barcode is used
- **WHEN** a user searches with a barcode that is not recorded
- **THEN** the system reports that no matching artwork exists
