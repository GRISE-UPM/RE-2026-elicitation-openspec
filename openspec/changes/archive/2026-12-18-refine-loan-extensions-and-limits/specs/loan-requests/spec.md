## ADDED Requirements

### Requirement: Maximum loan period
The system SHALL reject a loan request whose loan period is longer than six months.

#### Scenario: Exactly six months
- **WHEN** a request is registered for a loan of six months
- **THEN** the system accepts the request for review

#### Scenario: Longer than six months
- **WHEN** a request is registered for a loan of six months and one day
- **THEN** the system rejects the request
- **AND** records "loan period over six months" as the reason
