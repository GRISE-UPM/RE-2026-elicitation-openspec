# artwork-management Specification

## Purpose

Maintain museum artwork records and identify artworks whose categories are eligible for loans.

## Requirements

### Requirement: Artwork records contain required identifying fields
The system SHALL maintain artwork records containing the artwork title, artist name, date of creation, medium, and barcode number.

#### Scenario: Recording a new artwork
- **WHEN** a new artwork is recorded
- **THEN** the system SHALL store its title, artist name, date of creation, medium, and barcode number.

### Requirement: Loan eligibility is limited to eligible artwork categories
The system SHALL consider only paintings, sculptures, drawings, and installations eligible for loans based on their artwork category.

#### Scenario: Painting is eligible
- **WHEN** an artwork's category is painting
- **THEN** the artwork SHALL satisfy the category eligibility criterion.

#### Scenario: Sculpture is eligible
- **WHEN** an artwork's category is sculpture
- **THEN** the artwork SHALL satisfy the category eligibility criterion.

#### Scenario: Drawing is eligible
- **WHEN** an artwork's category is drawing
- **THEN** the artwork SHALL satisfy the category eligibility criterion.

#### Scenario: Installation is eligible
- **WHEN** an artwork's category is installation
- **THEN** the artwork SHALL satisfy the category eligibility criterion.

#### Scenario: Ineligible artwork category
- **WHEN** an artwork belongs to a category other than painting, sculpture, drawing, or installation
- **THEN** the system SHALL consider the artwork ineligible for lending.
