# loan-tracking Specification

## Purpose

Maintain accessible records of artwork loans, their locations and statuses.

## Requirements

### Requirement: Loan records

The system SHALL maintain a record of every artwork loan.

#### Scenario: A loan is recorded
- **WHEN** an artwork loan is recorded
- **THEN** the system SHALL retain a record of that loan

#### Scenario: Multiple loans
- **WHEN** multiple artwork loans are recorded
- **THEN** the system SHALL retain a record of each loan

### Requirement: Artwork location

The system SHALL allow museum staff to determine the current location of each artwork.

#### Scenario: Staff checks a location
- **WHEN** museum staff seek the current location of an artwork
- **THEN** the system SHALL make the current location available

### Requirement: Loan status

The system SHALL allow museum staff to monitor the status of each artwork loan.

#### Scenario: Staff checks a status
- **WHEN** museum staff seek the status of an artwork loan
- **THEN** the system SHALL make its status available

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

### Requirement: Late return fee

A late artwork return SHALL incur a fee of 100 euros per day. The system SHALL support determining the fee from the number of applicable late days.

#### Scenario: One late day
- **WHEN** an artwork is returned one applicable day late
- **THEN** the system SHALL determine a fee of 100 euros

#### Scenario: Multiple late days
- **WHEN** an artwork is returned three applicable days late
- **THEN** the system SHALL determine a fee of 300 euros

#### Scenario: On-time return
- **WHEN** an artwork is returned on or before its agreed return date
- **THEN** the system SHALL determine that no late-return fee is due under this rule
