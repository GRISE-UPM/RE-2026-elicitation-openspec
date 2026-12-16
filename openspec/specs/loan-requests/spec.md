# loan-requests Specification

## Purpose

Supports the intake and handling of artwork loan requests from eligible institutions, from reception through review and decision, including follow-up and required regional authorisation.

## Requirements

### Requirement: Accept requests from eligible borrowers
The system SHALL accept artwork loan requests from museums, foundations, and public institutions and SHALL apply the same request process to each eligible borrower type.

#### Scenario: Request from an eligible institution
- **WHEN** a museum, foundation, or public institution submits an artwork loan request
- **THEN** the system records it as an incoming request using the common loan request process

#### Scenario: Request from an ineligible borrower type
- **WHEN** a borrower that is not a museum, foundation, or public institution submits an artwork loan request
- **THEN** the system does not accept it as an eligible incoming request

### Requirement: Record incoming requests and reception date
The system SHALL maintain a record of each accepted incoming artwork loan request and its reception date.

#### Scenario: Incoming request is recorded
- **WHEN** an eligible artwork loan request is received
- **THEN** the system creates a request record and records the date it was received

### Requirement: Assign requests to the registrar's office
The system SHALL allow the director to assign an incoming loan request to the registrar's office.

#### Scenario: Director assigns a request
- **WHEN** the director assigns an incoming request to the registrar's office
- **THEN** the request is identified as assigned to that office

### Requirement: Organise requests by reception date
The system SHALL allow the registrar's office to organise incoming requests using their reception date to support prioritisation and urgency review.

#### Scenario: Registrar organises incoming requests
- **WHEN** the registrar's office views or organises incoming requests by reception date
- **THEN** the system presents the requests ordered by, and showing, their recorded reception dates

### Requirement: Review incoming requests
The system SHALL support the registrar's office reviewing incoming loan requests and recording that a request has been reviewed.

#### Scenario: Request review is recorded
- **WHEN** the registrar's office completes review of an incoming request
- **THEN** the system records the request as reviewed

### Requirement: Record approval decisions
The system SHALL support recording an approval decision for an incoming loan request.

#### Scenario: Approval decision is recorded
- **WHEN** an authorised decision maker records an approval decision for a request
- **THEN** the system records that decision against the request

### Requirement: Remind staff about incoming requests
The system SHALL support reminders for incoming loan requests that require attention.

#### Scenario: Request requires attention
- **WHEN** an incoming request is identified as requiring attention
- **THEN** the system provides a reminder associated with that request

### Requirement: Flag loans leaving the region for authorisation
The system SHALL identify an artwork loan request that involves an artwork leaving the region as requiring authorisation under regional heritage law.

#### Scenario: Artwork would leave the region
- **WHEN** a request involves an artwork leaving the region
- **THEN** the system flags the request as requiring regional heritage law authorisation

#### Scenario: Artwork would remain in the region
- **WHEN** a request does not involve an artwork leaving the region
- **THEN** the system does not flag it for regional heritage law authorisation on that basis
