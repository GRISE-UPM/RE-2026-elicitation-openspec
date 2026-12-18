# regulatory-compliance Specification

## Purpose

Enforces regional heritage law authorisation requirements for out-of-region artwork loans and safeguards borrowers' personal data against unauthorized access or disclosure.

## Requirements

### Requirement: Regional heritage authorisation for out-of-region loans
The system SHALL detect whether a borrowing museum is located outside the lending museum's region and MUST block dispatch of the artwork until a valid regional heritage law authorisation is recorded.

#### Scenario: Block out-of-region dispatch without heritage authorisation
- **GIVEN** an approved loan is destined for a borrowing museum outside the region and no regional heritage authorisation is recorded
- **WHEN** a registrar attempts to mark the artwork as dispatched
- **THEN** the system blocks dispatch and states that regional heritage law authorisation is required

#### Scenario: Permit out-of-region dispatch with recorded heritage authorisation
- **GIVEN** an approved loan is destined for a borrowing museum outside the region
- **WHEN** a registrar records a valid regional heritage authorisation reference and document covering the loan period before departure
- **THEN** the system marks the heritage compliance check as satisfied and allows dispatch to proceed

#### Scenario: Reject expired regional heritage authorisation
- **GIVEN** an approved out-of-region loan has a recorded heritage authorisation whose expiry date precedes the scheduled return date
- **WHEN** a registrar attempts to mark the artwork as dispatched
- **THEN** the system blocks dispatch and states that the heritage authorisation does not cover the full loan period

#### Scenario: In-region loan does not require out-of-region heritage authorisation
- **WHEN** a loan is destined for a borrowing museum inside the same region
- **THEN** the system marks out-of-region heritage authorisation as not required

### Requirement: Borrower personal data protection
The system SHALL protect borrowers' personal contact and identity data from unauthorized access, disclosure, or exposure in accordance with data protection requirements.

#### Scenario: Restrict borrower personal data to authorized staff
- **WHEN** an unauthorized or unauthenticated requester attempts to access borrower contact details
- **THEN** the system denies access and does not expose personal data

#### Scenario: Redact borrower personal data from public or visitor-facing views
- **WHEN** loan availability information is published to the collections catalogue or external summaries
- **THEN** the system omits all personal contact names, emails, phone numbers, and personal identifiers of borrower representatives

#### Scenario: Anonymize personal data while preserving institutional loan history
- **GIVEN** a completed loan's borrower representative requests erasure of personal data
- **WHEN** an authorized staff member executes personal data anonymization on that contact record
- **THEN** the system removes personal identifiers while keeping the artwork's institutional loan history intact
