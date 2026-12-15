# artwork-catalog Specification

## Purpose

Provides a catalog of artworks and ensures that an artwork is recorded before its loan can be approved.

## Requirements

### Requirement: Artwork records contain the specified catalog details
The system SHALL store each artwork's barcode number, title, artist's name, creation date, and medium in its catalog record.

#### Scenario: Artwork is recorded in the catalog
- **WHEN** an artwork is added to the catalog with its barcode number, title, artist's name, creation date, and medium
- **THEN** the system stores those details in the artwork's catalog record

### Requirement: Only cataloged artworks can be approved for loan
The system SHALL require an artwork to have a catalog record before approving a loan for that artwork.

#### Scenario: Loan approval for a cataloged artwork
- **GIVEN** the artwork has a catalog record
- **WHEN** a loan for that artwork is approved
- **THEN** the system permits the approval

#### Scenario: Loan approval for an artwork not in the catalog
- **GIVEN** the artwork does not have a catalog record
- **WHEN** a loan for that artwork is considered for approval
- **THEN** the system does not approve the loan
