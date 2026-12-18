# Spec Delta

## MODIFIED Requirements

### Requirement: Loan agreement preparation
The registrar SHALL sign loan agreements associated with artwork loans. The system SHALL support the registrar in preparing and maintaining those agreements.

#### Scenario: Registrar prepares a loan agreement
- **WHEN** the registrar prepares an agreement for an artwork loan
- **THEN** the system SHALL allow the agreement to be recorded and associated with the corresponding loan.

#### Scenario: Registrar consults a loan agreement
- **WHEN** the registrar consults a loan record with an associated agreement
- **THEN** the system SHALL provide access to the recorded agreement.

#### Scenario: Registrar signs a loan agreement
- **WHEN** the registrar signs an agreement for an artwork loan
- **THEN** the system SHALL allow the signed agreement to be recorded and associated with the corresponding loan.

### Requirement: Handling fee responsibility for ordinary arrangements
For artwork loans, the system SHALL record the museum as responsible for insurance and transportation costs. For ordinary loan arrangements, the system SHALL record the borrower as responsible only for paying the museum's handling fee.

This handling fee responsibility SHALL be maintained separately from late return fees and restoration obligations.

#### Scenario: Handling fee recorded for an ordinary arrangement
- **WHEN** a handling fee is recorded for an ordinary loan arrangement
- **THEN** the system SHALL associate the fee with the corresponding loan and identify the borrower as responsible for its payment.

#### Scenario: Museum responsible for insurance costs
- **WHEN** insurance cost responsibility is recorded for an artwork loan
- **THEN** the system SHALL identify the museum as responsible for those costs.

#### Scenario: Museum responsible for transportation costs
- **WHEN** transportation cost responsibility is recorded for an artwork loan
- **THEN** the system SHALL identify the museum as responsible for those costs.
