# Spec Delta

## ADDED Requirements

### Requirement: Artwork loan history

The system SHALL allow registrar's office staff to consult an artwork's recorded loan history while reviewing an incoming loan request.

#### Scenario: Consult history during request review
- **WHEN** registrar's office staff review a request for an artwork with recorded previous loans
- **THEN** the system SHALL make the recorded previous loans for that artwork available

#### Scenario: No recorded previous loans
- **WHEN** registrar's office staff review a request for an artwork with no recorded previous loans
- **THEN** the system SHALL indicate that no previous loans are recorded

### Requirement: Loan agreement records

The system SHALL support keeping loan agreements associated with their loan records.

#### Scenario: Record an agreement
- **WHEN** staff record a loan agreement
- **THEN** the system SHALL associate the agreement with the relevant loan

#### Scenario: Retrieve an agreement
- **WHEN** staff consult a loan with a recorded agreement
- **THEN** the system SHALL make the associated agreement available
