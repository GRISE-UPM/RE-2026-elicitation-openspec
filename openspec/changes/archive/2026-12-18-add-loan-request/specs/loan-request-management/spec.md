## ADDED Requirements

### Requirement: Eligible borrowers
The system SHALL accept loan requests only from museums, foundations and public institutions.

#### Scenario: Eligible institution
- **WHEN** a foundation submits a loan request
- **THEN** the request is accepted for review

#### Scenario: Private individual
- **WHEN** a private individual submits a loan request
- **THEN** the request is rejected because the borrower is not a museum, foundation or public institution

### Requirement: Lendable artwork types
The system SHALL allow loans only of paintings, sculptures, drawings and installations.

#### Scenario: Work of another type
- **WHEN** a request includes a work that is not a painting, sculpture, drawing or installation
- **THEN** the request for that work is rejected

### Requirement: Request lead time
The system SHALL require a loan request to be received at least 30 days before the opening.

#### Scenario: Request received too late
- **WHEN** a request is received 20 days before the opening
- **THEN** the system indicates that the request does not meet the 30-day lead time