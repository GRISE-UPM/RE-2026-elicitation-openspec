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

The system SHALL support management of the insurance certificate provided by the borrower for an artwork loan.

#### Scenario: Borrower provides certificate
- **WHEN** the borrower provides an insurance certificate for a loan
- **THEN** the system SHALL support recording the certificate for that loan

### Requirement: Certificate beneficiary

The insurance certificate SHALL name the lending museum as beneficiary.

#### Scenario: Beneficiary on certificate
- **WHEN** an insurance certificate is provided for a loan
- **THEN** the certificate SHALL name the lending museum as beneficiary

