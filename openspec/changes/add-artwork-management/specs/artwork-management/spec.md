# Spec Delta

## Purpose

Maintain museum artwork records and identify artworks whose categories are eligible for loans.

## ADDED Requirements

### Requirement: Artwork records contain required identifying fields
The system SHALL maintain artwork records containing the artwork title, artist name, date of creation, medium, and barcode number.

#### Scenario: Record includes all identifying fields
- **WHEN** an artwork record is maintained
- **THEN** the record includes the title, artist name, date of creation, medium, and barcode number

### Requirement: Loan eligibility is limited to eligible artwork categories
The system SHALL consider paintings, sculptures, drawings, and installations eligible for loans.

#### Scenario: Painting is eligible for a loan
- **WHEN** an artwork's category is painting
- **THEN** the artwork is eligible for a loan

#### Scenario: Sculpture is eligible for a loan
- **WHEN** an artwork's category is sculpture
- **THEN** the artwork is eligible for a loan

#### Scenario: Drawing is eligible for a loan
- **WHEN** an artwork's category is drawing
- **THEN** the artwork is eligible for a loan

#### Scenario: Installation is eligible for a loan
- **WHEN** an artwork's category is installation
- **THEN** the artwork is eligible for a loan
