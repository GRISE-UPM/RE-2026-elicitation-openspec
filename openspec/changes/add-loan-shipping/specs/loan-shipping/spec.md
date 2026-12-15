## Purpose

Control the conditions under which a work travels to the borrower: who carries it, whether it must be insured and who bears each cost.

## ADDED Requirements

### Requirement: Museum courier

The system SHALL require a courier from the museum to be assigned before a work leaves for the borrower.

#### Scenario: Courier assigned

- **WHEN** a courier from the museum is assigned to the transport
- **THEN** the system records who carries the work

#### Scenario: No courier

- **WHEN** the registrar's office tries to record the departure of a work without a courier
- **THEN** the system does not allow the departure

### Requirement: Insurance before departure

The system SHALL require insurance before departure for works worth 10,000 euros or more, and SHALL allow works worth less than 10,000 euros to travel without it.

#### Scenario: Insurance missing

- **GIVEN** a work worth 10,000 euros or more
- **WHEN** the registrar's office tries to record its departure without insurance
- **THEN** the system does not allow the departure

#### Scenario: Work below the limit

- **GIVEN** a work worth less than 10,000 euros
- **WHEN** the registrar's office records its departure without insurance
- **THEN** the system does not block the departure for lack of insurance

### Requirement: Costs of the loan

The system SHALL charge the borrower only the handling fee, and SHALL record the costs of insurance and transport as paid by the museum.

#### Scenario: Costs shared out

- **WHEN** the registrar's office records the costs of a loan
- **THEN** the borrower's charge contains only the handling fee
- **AND** insurance and transport are recorded as costs of the museum
