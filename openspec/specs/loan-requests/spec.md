# loan-requests Specification

## Purpose

Records the requests that museums, foundations and public institutions send to borrow the museum's artworks for an exhibition.

## Requirements

### Requirement: Record a loan request
The system SHALL let registrar's office staff record a loan request received from a borrower. The request SHALL name the borrower, the borrower's kind, the artworks, the exhibition opening date, the return date and the date the request arrived. The system SHALL record an accepted request as pending a decision.

#### Scenario: Request from a museum in time
- **GIVEN** a museum and an exhibition that opens in 45 days
- **WHEN** staff record the museum's loan request
- **THEN** the system records the request as pending a decision

### Requirement: Only eligible borrowers
The system SHALL accept loan requests only from museums, foundations and public institutions. It SHALL refuse any other borrower's request and say why. A refused request SHALL NOT await a decision.

#### Scenario: Request from a foundation
- **GIVEN** a foundation and an exhibition that opens in 45 days
- **WHEN** staff record the foundation's loan request
- **THEN** the system records the request as pending a decision

#### Scenario: Request from a public institution
- **GIVEN** a public institution and an exhibition that opens in 45 days
- **WHEN** staff record the public institution's loan request
- **THEN** the system records the request as pending a decision

#### Scenario: Request from a private collector
- **GIVEN** a private collector
- **WHEN** staff record the collector's loan request
- **THEN** the system refuses the request
- **AND** says that only museums, foundations and public institutions can borrow artworks

### Requirement: Thirty days' notice
The system SHALL accept a loan request only if it arrives at least thirty days before the exhibition opens. It SHALL refuse a later request and say why. A refused request SHALL NOT await a decision.

#### Scenario: Request arrives thirty days before the opening
- **GIVEN** a museum and an exhibition that opens 30 days after the request arrived
- **WHEN** staff record the museum's loan request
- **THEN** the system records the request as pending a decision

#### Scenario: Request arrives twenty-nine days before the opening
- **GIVEN** a museum and an exhibition that opens 29 days after the request arrived
- **WHEN** staff record the museum's loan request
- **THEN** the system refuses the request
- **AND** says that requests must arrive at least thirty days before the opening
