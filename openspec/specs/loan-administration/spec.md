# loan-administration Specification

## Purpose

Support the registrar in preparing loan agreements and maintaining loan records, including the handling-fee responsibility for ordinary loan arrangements.

## Requirements

### Requirement: Loan agreement preparation
The system SHALL support the registrar in preparing and maintaining loan agreements associated with artwork loans.

#### Scenario: Registrar prepares a loan agreement
- **WHEN** the registrar prepares an agreement for an artwork loan
- **THEN** the system SHALL allow the agreement to be recorded and associated with the corresponding loan.

#### Scenario: Registrar consults a loan agreement
- **WHEN** the registrar consults a loan record with an associated agreement
- **THEN** the system SHALL provide access to the recorded agreement.

### Requirement: Handling fee responsibility for ordinary arrangements
For ordinary loan arrangements, the system SHALL record the borrower as responsible for paying the museum's handling fee.

This handling fee responsibility SHALL be maintained separately from late return fees and restoration obligations.

#### Scenario: Handling fee recorded for an ordinary arrangement
- **WHEN** a handling fee is recorded for an ordinary loan arrangement
- **THEN** the system SHALL associate the fee with the corresponding loan and identify the borrower as responsible for its payment.
