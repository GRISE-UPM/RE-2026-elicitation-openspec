# artwork-tracking Specification

## Purpose

Lets the registrar know at any moment where each artwork of the museum is, when and where it was last seen, and whether it is already committed to a loan.

## Requirements

### Requirement: Current location of each artwork
The system SHALL keep the current location of every artwork of the museum and show it to the registrar on request.

#### Scenario: Registrar looks up an artwork
- **WHEN** the registrar looks up an artwork
- **THEN** the system shows the artwork's current location

#### Scenario: Artwork is on loan
- **GIVEN** an artwork has been shipped to a borrowing institution
- **WHEN** the registrar looks up the artwork
- **THEN** the system shows the borrowing institution as its current location

### Requirement: Last sighting of each artwork
The system SHALL record, for every artwork, the date and the place where it was last seen.

#### Scenario: New sighting recorded
- **WHEN** the registrar records that an artwork has been seen at a place on a date
- **THEN** the system shows that date and place as the artwork's last sighting

### Requirement: Location history of each artwork
The system SHALL keep the list of past locations of every artwork, with the date on which each one started, so that previous locations are not lost when the current location changes.

#### Scenario: Location changes
- **GIVEN** an artwork is at location A
- **WHEN** its location changes to B
- **THEN** the current location is B
- **AND** the artwork's location history shows that it was at A before, and since when

### Requirement: Availability check on a new loan request
The system SHALL tell the registrar, when a loan request for an artwork is registered, whether that artwork is already committed to another loan.

#### Scenario: Requested artwork is already on loan
- **GIVEN** an artwork is committed to a loan to institution X
- **WHEN** the registrar registers a new loan request for that artwork from institution Y
- **THEN** the system warns that the artwork is already committed to the loan to institution X
- **AND** shows that loan so that its paperwork can be reached directly

#### Scenario: Requested artwork is free
- **GIVEN** an artwork is not committed to any loan
- **WHEN** the registrar registers a loan request for it
- **THEN** the system does not show any availability warning
