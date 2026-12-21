# Spec Delta

## MODIFIED Requirements

### Requirement: Insurance coordination
The system SHALL allow registrar staff to record insurance coverage information for artwork loans.

#### Scenario: Artwork is insured
- **WHEN** registrar staff record insurance coverage
- **THEN** the system retains the insurance provider and coverage information

#### Scenario: Artwork qualifies for the insurance exemption
- **WHEN** an artwork is valued below EUR 10,000
- **THEN** the system allows registrar staff to record that insurance is not required under the stated exemption

#### Scenario: Insured loan has an individual policy
- **WHEN** registrar staff establish insurance for an insured loan
- **THEN** the system requires a policy associated with that loan and does not reuse the policy details of another insured loan

### Requirement: Coverage before transportation
The system SHALL prevent the release of an artwork requiring insurance for transportation unless the required insurance coverage has been established.

#### Scenario: Required insurance is established
- **WHEN** staff assess insurance readiness before dispatch and the required coverage is established
- **THEN** the system records the insurance condition as satisfied

#### Scenario: Required insurance is missing
- **WHEN** staff attempt to authorize dispatch without the required insurance coverage
- **THEN** the system prevents dispatch authorization and identifies the missing coverage

#### Scenario: Coverage period is recorded
- **WHEN** insurance is established for an insured loan
- **THEN** the system records coverage from departure from the museum gallery until the artwork is back on display

#### Scenario: Declared value determines coverage
- **WHEN** the borrower declares the artwork value
- **THEN** the system records that declared amount as the insured coverage amount

#### Scenario: Certificate names the museum beneficiary
- **WHEN** the insurance certificate is recorded
- **THEN** the system requires the museum to be named as beneficiary

#### Scenario: Excluded deterioration is recorded
- **WHEN** insurance terms are associated with a loan
- **THEN** the system records that wear and tear and gradual deterioration are excluded

### Requirement: Borrower insurance certificate
The system SHALL track the deadline for the borrower to provide the insurance certificate within one week after the arrival of an insured artwork.

#### Scenario: Artwork arrival is recorded
- **WHEN** the arrival date of an insured artwork is recorded
- **THEN** the system records the certificate deadline as one week after arrival

#### Scenario: Certificate is overdue
- **WHEN** the certificate deadline passes without receipt of the required certificate
- **THEN** the system identifies the certificate as overdue for registrar follow-up

#### Scenario: Certificate beneficiary is missing
- **WHEN** the borrower provides a certificate that does not name the museum as beneficiary
- **THEN** the system identifies the certificate as incomplete for insurance follow-up

### Requirement: Transportation coordination
The system SHALL allow registrar staff to record transportation arrangements with the shipping company for approved artwork loans.

#### Scenario: Transport arrangements are recorded
- **WHEN** registrar staff enter transportation information
- **THEN** the system associates an approved fine-art carrier from the museum's approved list with the relevant loan

#### Scenario: Unapproved carrier is selected
- **WHEN** registrar staff select a shipping company outside the museum's approved fine-art carrier list
- **THEN** the system rejects the carrier selection

#### Scenario: Artwork has its own crate
- **WHEN** transportation arrangements are recorded for an artwork
- **THEN** the system requires that artwork to be assigned to its own crate

#### Scenario: High-value custom climate crate is required
- **WHEN** an artwork is valued above EUR 200,000
- **THEN** the system requires a custom climate-controlled crate

#### Scenario: Lower-value artwork uses standard crate
- **WHEN** an artwork is valued at or below EUR 200,000
- **THEN** the system does not require a custom climate-controlled crate

#### Scenario: High-value artwork has a museum courier
- **WHEN** an artwork is valued above EUR 100,000
- **THEN** the system requires a museum courier for the loan transportation
