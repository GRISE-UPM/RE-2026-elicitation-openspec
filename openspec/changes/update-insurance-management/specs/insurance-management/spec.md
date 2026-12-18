# Spec Delta

## ADDED Requirements

### Requirement: Insurance certificate beneficiary recording and checking
The system SHALL support recording the beneficiary named on an insurance certificate and checking whether it names Riverside Regional Museum.

#### Scenario: Certificate beneficiary recorded
- **WHEN** a beneficiary is named on an insurance certificate for an artwork loan
- **THEN** the system SHALL allow the named beneficiary to be recorded with the certificate.

#### Scenario: Certificate beneficiary checked
- **WHEN** the system checks the beneficiary recorded for an insurance certificate
- **THEN** the system SHALL indicate whether the certificate names Riverside Regional Museum.

## MODIFIED Requirements

### Requirement: Insurance certificate deadline
The system SHALL track whether the borrower sends the required insurance certificate within one week after the artwork arrives. The required insurance certificate SHALL name Riverside Regional Museum as beneficiary.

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
