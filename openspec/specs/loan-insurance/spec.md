# loan-insurance Specification

## Purpose

Enables museum staff to record and consult borrower insurance information for artwork loans, including verification of the museum as beneficiary.

## Requirements

### Requirement: Record borrower insurance value

The system SHALL record the insurance value provided by the borrower for an artwork loan.

#### Scenario: Borrower provides an insurance value

- **WHEN** the insurance value provided by the borrower is recorded for an artwork loan
- **THEN** the system SHALL associate that insurance value with the artwork loan

### Requirement: Verify insurance beneficiary

The system SHALL verify that the insurance certificate names Riverside Regional Museum as the beneficiary.

#### Scenario: Certificate names the museum as beneficiary

- **WHEN** an insurance certificate names Riverside Regional Museum as the beneficiary
- **THEN** the system SHALL record that the beneficiary verification is satisfied

#### Scenario: Certificate does not name the museum as beneficiary

- **WHEN** an insurance certificate does not name Riverside Regional Museum as the beneficiary
- **THEN** the system SHALL record that the beneficiary verification is not satisfied

### Requirement: Consult artwork loan insurance status

The system SHALL allow museum staff to consult the insurance status associated with an artwork loan.

#### Scenario: Museum staff consults insurance status

- **WHEN** museum staff selects an artwork loan
- **THEN** the system SHALL provide the recorded insurance value and beneficiary verification status
