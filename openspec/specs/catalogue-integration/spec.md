# catalogue-integration Specification

## Purpose

Uses the museum's existing collections catalogue as the only list of works that loans can name.

## Requirements

### Requirement: Loans name works from the catalogue
The system SHALL accept a loan request only if every work it names is in the collections catalogue. It SHALL refuse a request naming any other work and say which one.

#### Scenario: All works are in the catalogue
- **GIVEN** a museum asking for two works that are both in the catalogue, for an exhibition that opens in 45 days
- **WHEN** staff record the request
- **THEN** the system records the request as pending a decision

#### Scenario: A work is not in the catalogue
- **GIVEN** a request naming a work that is not in the catalogue
- **WHEN** staff record the request
- **THEN** the system refuses the request
- **AND** says which work is not in the catalogue

### Requirement: Catalogue details are shown, not copied
The system SHALL show a work's details from the catalogue and SHALL NOT keep its own copy to edit. The system SHALL NOT change the catalogue.

#### Scenario: Catalogue details change
- **GIVEN** a work on a loan
- **AND** the work's title is corrected in the catalogue
- **WHEN** a user looks at the loan
- **THEN** the system shows the corrected title
