# loan-requests Specification

## Purpose

Lets the registrar's office register the loan requests that museums, foundations and public institutions send for works of the museum's collection, reject those that are not eligible, arrive with less than thirty days' notice or ask for more than six months, and never lose a request.

## Requirements

### Requirement: Register a loan request
The system SHALL allow a registrar's office user to register a loan request containing the barcode of the work, the borrower's name, the name of the exhibition, the dates of the loan including the exhibition opening date, and the borrower's contact information.

#### Scenario: Complete request
- **WHEN** a registrar's office user submits a request with all required fields
- **THEN** the system registers the request as received
- **AND** records the date on which it was received

#### Scenario: Missing field
- **WHEN** a registrar's office user submits a request without one of the required fields
- **THEN** the system does not register the request
- **AND** tells the user which fields are missing

### Requirement: Never lose a request
The system SHALL keep every registered request, with its received date, so that it can be found later by borrower, work barcode, exhibition or status.

#### Scenario: Find an old request
- **WHEN** a user searches for the requests of a borrower
- **THEN** the system lists every request registered for that borrower, whatever its status

### Requirement: Eligible borrowers
The system SHALL accept loan requests only from museums, foundations and public institutions.

#### Scenario: Eligible borrower
- **WHEN** a request is registered for a foundation
- **THEN** the system accepts the request for review

#### Scenario: Ineligible borrower
- **WHEN** a request is registered for a private individual
- **THEN** the system rejects the request
- **AND** records "borrower not eligible" as the reason

### Requirement: Eligible works
The system SHALL accept requests only for paintings, sculptures, drawings and installations that belong to the museum's own collection.

#### Scenario: Eligible work
- **WHEN** a request is registered for a sculpture of the museum's collection
- **THEN** the system accepts the request for review

#### Scenario: Ineligible work
- **WHEN** a request is registered for a work that is not of one of the four types or is not in the museum's collection
- **THEN** the system rejects the request
- **AND** records "work not eligible" as the reason

### Requirement: Minimum notice before the opening
The system SHALL reject a request that reaches the museum fewer than thirty days before the opening of the exhibition at the borrowing museum.

#### Scenario: Request exactly thirty days before the opening
- **WHEN** a request is received thirty days before the exhibition opens
- **THEN** the system accepts the request for review

#### Scenario: Request too late
- **WHEN** a request is received twenty-nine days before the exhibition opens
- **THEN** the system rejects the request
- **AND** records "insufficient notice" as the reason

### Requirement: Maximum loan period
The system SHALL reject a loan request whose loan period is longer than six months.

#### Scenario: Exactly six months
- **WHEN** a request is registered for a loan of six months
- **THEN** the system accepts the request for review

#### Scenario: Longer than six months
- **WHEN** a request is registered for a loan of six months and one day
- **THEN** the system rejects the request
- **AND** records "loan period over six months" as the reason
