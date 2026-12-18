# insurance-management Specification

## Purpose

Track artwork insurance, insured values, coverage periods, and insurance certificates for artwork loans.

## Requirements

### Requirement: Artwork insurance tracking
The system SHALL maintain insurance information for artworks involved in loans, including whether an artwork is insured.

#### Scenario: Insured artwork
- **WHEN** an artwork is insured for a loan
- **THEN** the system SHALL maintain its insurance information.

#### Scenario: Uninsured artwork
- **WHEN** an artwork travels without insurance
- **THEN** the system SHALL record that the artwork is uninsured.

### Requirement: Insurance exemption threshold
The system SHALL recognise artworks valued strictly below 10,000 euros as eligible to travel without insurance.

#### Scenario: Artwork valued below the threshold
- **WHEN** an artwork is valued below 10,000 euros
- **THEN** the system SHALL identify the artwork as eligible for the insurance exemption.

#### Scenario: Artwork valued at the threshold
- **WHEN** an artwork is valued at exactly 10,000 euros
- **THEN** the system SHALL NOT consider the artwork eligible for the stated insurance exemption.

#### Scenario: Artwork valued above the threshold
- **WHEN** an artwork is valued above 10,000 euros
- **THEN** the system SHALL NOT consider the artwork eligible for the stated insurance exemption.

### Requirement: Borrower-supplied insured value
The system SHALL record the insured value supplied by the borrower for the artwork.

#### Scenario: Borrower provides insured value
- **WHEN** the borrower supplies an insured value
- **THEN** the system SHALL record that value as the artwork's insured value for the loan.

### Requirement: Insurance coverage period
The system SHALL support tracking insurance coverage from the moment the artwork leaves the museum gallery until it is back on display at the museum.

#### Scenario: Artwork departs from the museum
- **WHEN** an insured artwork leaves the museum gallery
- **THEN** the system SHALL identify its departure as the required beginning of the insurance coverage period.

#### Scenario: Artwork returns but is not yet displayed
- **WHEN** an insured artwork has returned to the museum but is not yet back on display
- **THEN** the system SHALL recognise that insurance coverage is still required.

#### Scenario: Artwork returns to display
- **WHEN** an insured artwork is back on display at the museum
- **THEN** the system SHALL identify this event as the end of the required insurance coverage period.

### Requirement: Insurance certificate deadline
The system SHALL track whether the borrower sends the required insurance certificate within one week after the artwork arrives.

#### Scenario: Certificate sent on time
- **WHEN** the borrower sends the insurance certificate within one week after the artwork arrives
- **THEN** the system SHALL record the certificate as submitted within the required deadline.

#### Scenario: Certificate sent late
- **WHEN** the borrower sends the insurance certificate more than one week after the artwork arrives
- **THEN** the system SHALL identify the certificate submission as late.

#### Scenario: Certificate missing after the deadline
- **WHEN** the certificate submission deadline has passed
- **AND** a required insurance certificate has not been submitted
- **THEN** the system SHALL identify the certificate as outstanding and overdue.

### Requirement: Insurance certificate beneficiary
Insurance certificates for artwork loans SHALL name Riverside Regional Museum as the beneficiary. The system SHALL support recording and checking the named beneficiary.

#### Scenario: Certificate beneficiary recorded
- **WHEN** an insurance certificate is recorded for an artwork loan
- **THEN** the system SHALL support recording the named beneficiary associated with that certificate.

#### Scenario: Correct beneficiary
- **WHEN** an insurance certificate identifies Riverside Regional Museum as the beneficiary
- **THEN** the system SHALL identify the beneficiary requirement as satisfied.

#### Scenario: Incorrect beneficiary
- **WHEN** an insurance certificate identifies another institution as the beneficiary instead of Riverside Regional Museum
- **THEN** the system SHALL identify the beneficiary requirement as not satisfied.

#### Scenario: Beneficiary missing
- **WHEN** an insurance certificate does not name a beneficiary
- **THEN** the system SHALL identify the required beneficiary information as missing.
