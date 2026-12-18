# insurance-management Specification

## Purpose

Support management of insurance certificates for approved artwork loans.

## Requirements

### Requirement: Insurance process timing

The insurance process SHALL start after loan approval, and the system SHALL support that process.

#### Scenario: Approved loan
- **WHEN** a loan has been approved and the insurance process starts
- **THEN** the system SHALL support that process

### Requirement: Borrower certificate

For insured artwork loans, the system SHALL support recording the borrower's insurance certificate and identifying whether it was received within one week after arrival at the borrowing institution.

#### Scenario: Borrower provides certificate
- **WHEN** the borrower provides an insurance certificate for an insured loan
- **THEN** the system SHALL support recording the certificate for that loan

#### Scenario: Certificate received within a week
- **WHEN** the borrower provides the certificate within one week after arrival at the borrowing institution
- **THEN** the system SHALL identify that the stated certificate deadline is met

#### Scenario: Certificate received later than one week
- **WHEN** the borrower provides the certificate more than one week after arrival at the borrowing institution
- **THEN** the system SHALL identify that the stated certificate deadline is not met

### Requirement: Certificate beneficiary

The insurance certificate SHALL name the lending museum as beneficiary.

#### Scenario: Beneficiary on certificate
- **WHEN** an insurance certificate is provided for a loan
- **THEN** the certificate SHALL name the lending museum as beneficiary

### Requirement: Insurance coverage period

For an insured artwork loan, insurance SHALL cover the period from the artwork leaving the lending museum gallery until it is back on display at the lending museum.

#### Scenario: Artwork is in transit
- **WHEN** an insured artwork has left the lending museum gallery and has not returned
- **THEN** the required coverage period SHALL include that time

#### Scenario: Returned artwork awaiting display
- **WHEN** an insured artwork has returned to the lending museum but has not yet been put back on display
- **THEN** the required coverage period SHALL continue until it is back on display

### Requirement: Low-value insurance exception

An artwork worth less than 10,000 euros SHALL be allowed to travel without insurance.

#### Scenario: Below threshold
- **WHEN** an artwork is worth less than 10,000 euros
- **THEN** the low-value insurance exception SHALL apply

#### Scenario: At the threshold
- **WHEN** an artwork is worth exactly 10,000 euros
- **THEN** the less-than-10,000-euro exception SHALL NOT apply

#### Scenario: Above the threshold
- **WHEN** an artwork is worth more than 10,000 euros
- **THEN** the less-than-10,000-euro exception SHALL NOT apply

### Requirement: Insurance coverage exclusions

Insurance SHALL exclude normal wear and tear and gradual deterioration.

#### Scenario: Wear and tear
- **WHEN** damage consists of normal wear and tear
- **THEN** the damage SHALL be excluded from insurance coverage

#### Scenario: Gradual deterioration
- **WHEN** damage consists of gradual deterioration
- **THEN** the damage SHALL be excluded from insurance coverage
