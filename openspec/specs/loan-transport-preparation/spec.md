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

The system SHALL allow registrar staff to record transportation arrangements with a shipping company selected from the museum's approved fine-art carrier list for approved artwork loans.

#### Scenario: Transport arrangements are recorded

- **WHEN** registrar staff select an approved fine-art carrier and enter transportation information
- **THEN** the system associates the carrier and transport arrangements with the relevant loan

#### Scenario: Unapproved carrier is selected

- **WHEN** registrar staff select a carrier outside the museum's approved list
- **THEN** the system prevents the carrier selection

### Requirement: Regional heritage authorization

The system SHALL allow registrar staff to record applicable regional heritage authorization requirements and their fulfillment status for artworks transported outside the region.

#### Scenario: Artwork is transported outside the region

- **WHEN** registrar staff prepare an out-of-region loan
- **THEN** the system allows them to record the applicable authorization requirements and supporting evidence

#### Scenario: Required authorization is missing

- **WHEN** staff assess dispatch readiness and an applicable authorization requirement remains unsatisfied
- **THEN** the system identifies the outstanding authorization and prevents dispatch authorization

### Requirement: Individual artwork crate

The system SHALL support a separate transportation crate assignment for each artwork.

#### Scenario: Artworks are assigned to individual crates

- **WHEN** multiple artworks are prepared for transportation
- **THEN** the system requires a separate crate assignment for each artwork

### Requirement: Custom climate-controlled crates

The system SHALL restrict the use of custom climate-controlled crates to artworks valued above EUR 200,000.

#### Scenario: Artwork is within the permitted value range

- **WHEN** an artwork is valued above EUR 200,000
- **THEN** the system permits the assignment of a custom climate-controlled crate

#### Scenario: Artwork is outside the permitted value range

- **WHEN** an artwork is valued at or below EUR 200,000
- **THEN** the system prevents the assignment of a custom climate-controlled crate

### Requirement: Museum courier

The system SHALL require a museum courier assignment for each artwork valued above EUR 100,000 before transportation.

#### Scenario: Required courier is assigned

- **WHEN** a museum courier is assigned to an artwork valued above EUR 100,000
- **THEN** the system records the courier requirement as satisfied

#### Scenario: Required courier is missing

- **WHEN** an artwork valued above EUR 100,000 has no assigned museum courier
- **THEN** the system identifies the missing courier requirement

### Requirement: Borrower-declared artwork value

The system SHALL allow registrar staff to record the artwork value declared by the borrowing institution.

#### Scenario: Declared artwork value is received

- **WHEN** registrar staff record the value declared by the borrower
- **THEN** the system associates the declared value with the relevant artwork loan

### Requirement: Individual insurance policy

The system SHALL require a separate insurance policy for each insured loan.

#### Scenario: Insurance policy is recorded

- **WHEN** insurance coverage is recorded for an insured loan
- **THEN** the system associates an individual insurance policy with that loan

#### Scenario: Existing policy is associated with another loan

- **WHEN** staff attempt to reuse an insurance policy assigned to a different loan
- **THEN** the system identifies that a separate policy is required

### Requirement: Insured artwork value

The system SHALL require the insured amount to correspond to the artwork value declared by the borrower.

#### Scenario: Insured amount is recorded

- **WHEN** staff enter insurance coverage information
- **THEN** the system identifies whether the insured amount matches the declared artwork value

### Requirement: Insurance beneficiary

The system SHALL require the insurance certificate to identify the museum as the beneficiary.

#### Scenario: Certificate identifies the museum

- **WHEN** a certificate naming the museum as beneficiary is recorded
- **THEN** the system identifies the beneficiary requirement as satisfied

#### Scenario: Certificate does not identify the museum

- **WHEN** a certificate does not name the museum as beneficiary
- **THEN** the system identifies the outstanding beneficiary requirement

### Requirement: Insurance coverage period

The system SHALL record the required insurance coverage period from departure from the museum gallery until the artwork is back on display at the museum.

#### Scenario: Insurance coverage is reviewed

- **WHEN** registrar staff review the insurance coverage period
- **THEN** the system identifies the required departure and return-to-display coverage milestones

### Requirement: Insurance exclusions

The system SHALL record wear and tear and gradual deterioration as exclusions from the artwork insurance coverage.

#### Scenario: Insurance exclusions are reviewed

- **WHEN** registrar staff view the recorded insurance terms
- **THEN** the system identifies wear and tear and gradual deterioration as excluded conditions

### Requirement: Museum transportation costs

The system SHALL allow registrar staff to record transportation costs as expenses covered by the museum.

#### Scenario: Transportation cost is recorded

- **WHEN** a transportation cost is associated with an artwork loan
- **THEN** the system records the museum as responsible for that cost
