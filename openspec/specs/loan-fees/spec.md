# loan-fees Specification

## Purpose

Records what each loan costs and who pays it: the borrower pays the handling fee, and the museum pays the insurance and the transport.

## Requirements

### Requirement: Handling fee paid by the borrower
The system SHALL let registrar's office staff record the handling fee of an approved loan and when the borrower pays it. The system SHALL show the fee as owed by the borrower until it is paid.

#### Scenario: Fee recorded
- **GIVEN** an approved loan
- **WHEN** staff record a handling fee of €500
- **THEN** the system shows €500 owed by the borrower

#### Scenario: Fee paid
- **GIVEN** a loan whose borrower owes a €500 handling fee
- **WHEN** staff record that the borrower paid it
- **THEN** the system shows nothing owed by the borrower

### Requirement: Insurance and transport paid by the museum
The system SHALL let registrar's office staff record a loan's insurance and transport costs as paid by the museum. The system SHALL NOT add them to what the borrower owes.

#### Scenario: Borrower owes only the fee
- **GIVEN** an approved loan with a €500 handling fee, €2,000 of insurance and €3,000 of transport
- **WHEN** a user looks at the loan's costs
- **THEN** the system shows €500 owed by the borrower
- **AND** €5,000 paid by the museum
