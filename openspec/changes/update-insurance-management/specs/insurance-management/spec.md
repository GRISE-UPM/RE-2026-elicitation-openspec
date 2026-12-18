# Spec Delta

## ADDED Requirements


## ADDED Requirements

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
