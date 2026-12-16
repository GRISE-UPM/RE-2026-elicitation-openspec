# Spec Delta

## Purpose

Coordinates loan availability checks and lifecycle-status exchange with the museum's collections catalogue.

## ADDED Requirements

### Requirement: Availability is validated before a loan request is accepted
The system SHALL obtain an availability result from the collections catalogue for each requested artwork before accepting a submitted loan request.

#### Scenario: Catalogue reports the artwork is available
- **WHEN** a loan request is submitted and the collections catalogue reports the requested artwork is available
- **THEN** the system continues the request's other acceptance checks

#### Scenario: Catalogue reports the artwork is unavailable
- **WHEN** a loan request is submitted and the collections catalogue reports the requested artwork is unavailable
- **THEN** the system rejects the request and identifies the unavailable artwork

#### Scenario: Catalogue cannot validate availability
- **WHEN** a loan request is submitted and the system cannot obtain a valid availability result from the collections catalogue
- **THEN** the system does not accept the request and indicates that availability could not be validated

### Requirement: Loan status changes are shared with the collections catalogue
The system SHALL send each loan's updated lifecycle status to the collections catalogue when that status changes.

#### Scenario: A loan's lifecycle status changes
- **WHEN** the system records a new lifecycle status for a loan
- **THEN** the system sends the loan reference and updated status to the collections catalogue
