# Spec Delta

## ADDED Requirements

### Requirement: Insurance coverage period

Insurance SHALL cover an insured artwork from its departure from the lending museum until it is back on display there.

#### Scenario: Insured loan
- **WHEN** an insured artwork leaves the museum
- **THEN** coverage SHALL continue until it is back on display

### Requirement: Low-value insurance exception

An artwork worth less than 10,000 euros SHALL be allowed to travel without insurance.

#### Scenario: Below threshold
- **WHEN** an artwork is worth less than 10,000 euros
- **THEN** the low-value insurance exception SHALL apply

### Requirement: Insurance coverage exclusions

Insurance SHALL exclude normal wear and tear and gradual deterioration.

#### Scenario: Excluded damage
- **WHEN** damage consists of normal wear and tear or gradual deterioration
- **THEN** the damage SHALL be excluded from coverage

## MODIFIED Requirements

### Requirement: Borrower certificate

The system SHALL support management of the insurance certificate provided by the borrower for an insured artwork loan. The borrower SHALL provide it within one week after the artwork arrives at the borrowing institution.

#### Scenario: Borrower provides certificate
- **WHEN** the borrower provides an insurance certificate for an insured loan
- **THEN** the system SHALL support recording the certificate for that loan

#### Scenario: Certificate deadline
- **WHEN** an insured artwork arrives at the borrowing institution
- **THEN** the borrower SHALL provide the certificate within one week after arrival
