# loan-administration Specification

## Purpose

Support the registrar in preparing loan agreements and maintaining loan records, including the handling-fee responsibility for ordinary loan arrangements.

## Requirements

### Requirement: Loan agreement preparation
The registrar SHALL sign loan agreements associated with artwork loans. The system SHALL support the registrar in preparing, recording, and maintaining these agreements.

#### Scenario: Registrar prepares a loan agreement
- **WHEN** the registrar prepares an agreement for an artwork loan
- **THEN** the system SHALL allow the agreement to be recorded and associated with the corresponding loan.

#### Scenario: Registrar consults a loan agreement
- **WHEN** the registrar consults a loan record with an associated agreement
- **THEN** the system SHALL provide access to the recorded agreement.

#### Scenario: Registrar signs a loan agreement
- **WHEN** the registrar signs an agreement for an artwork loan
- **THEN** the system SHALL support recording the signed agreement and associating it with the corresponding loan.

### Requirement: Handling fee responsibility for ordinary arrangements
The museum SHALL be responsible for insurance and transportation costs associated with artwork loans. For ordinary loan costs, the borrower SHALL be responsible only for paying the museum's handling fee.

The system SHALL support recording these cost responsibilities separately from late return fees and restoration obligations.

#### Scenario: Handling fee recorded for an ordinary arrangement
- **WHEN** a handling fee is recorded for an ordinary loan arrangement
- **THEN** the system SHALL associate the fee with the corresponding loan and identify the borrower as responsible for its payment.

#### Scenario: Museum responsible for insurance costs
- **WHEN** insurance cost responsibility is recorded for an artwork loan
- **THEN** the system SHALL identify the museum as responsible for those costs.

#### Scenario: Museum responsible for transportation costs
- **WHEN** transportation cost responsibility is recorded for an artwork loan
- **THEN** the system SHALL identify the museum as responsible for those costs.
