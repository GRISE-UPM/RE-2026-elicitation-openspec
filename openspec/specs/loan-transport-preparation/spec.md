# loan-transport-preparation Specification

## Purpose

Supports insurance coordination, transportation preparation, and regional heritage authorization for approved artwork loans.

## Requirements

### Requirement: Insurance coordination

The system SHALL allow registrar staff to record insurance coverage information for artwork loans.

#### Scenario: Artwork is insured

- **WHEN** registrar staff record insurance coverage
- **THEN** the system retains the insurance provider and coverage information

#### Scenario: Artwork qualifies for the insurance exemption

- **WHEN** an artwork is valued below EUR 10,000
- **THEN** the system allows registrar staff to record that insurance is not required under the stated exemption

### Requirement: Coverage before transportation

The system SHALL prevent the release of an artwork requiring insurance for transportation unless the required insurance coverage has been established.

#### Scenario: Required insurance is established

- **WHEN** staff assess insurance readiness before dispatch and the required coverage is established
- **THEN** the system records the insurance condition as satisfied

#### Scenario: Required insurance is missing

- **WHEN** staff attempt to authorize dispatch without the required insurance coverage
- **THEN** the system prevents dispatch authorization and identifies the missing coverage

### Requirement: Borrower insurance certificate

The system SHALL track the deadline for the borrower to provide the insurance certificate within one week after the arrival of an insured artwork.

#### Scenario: Artwork arrival is recorded

- **WHEN** the arrival date of an insured artwork is recorded
- **THEN** the system records the certificate deadline as one week after arrival

#### Scenario: Certificate is overdue

- **WHEN** the certificate deadline passes without receipt of the required certificate
- **THEN** the system identifies the certificate as overdue for registrar follow-up

### Requirement: Transportation coordination

The system SHALL allow registrar staff to record transportation arrangements with the shipping company for approved artwork loans.

#### Scenario: Transport arrangements are recorded

- **WHEN** registrar staff enter transportation information
- **THEN** the system associates the shipping company and transport arrangements with the relevant loan

### Requirement: Regional heritage authorization

The system SHALL allow registrar staff to record applicable regional heritage authorization requirements and their fulfillment status for artworks transported outside the region.

#### Scenario: Artwork is transported outside the region

- **WHEN** registrar staff prepare an out-of-region loan
- **THEN** the system allows them to record the applicable authorization requirements and supporting evidence

#### Scenario: Required authorization is missing

- **WHEN** staff assess dispatch readiness and an applicable authorization requirement remains unsatisfied
- **THEN** the system identifies the outstanding authorization and prevents dispatch authorization
