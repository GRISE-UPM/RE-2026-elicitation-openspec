# Spec Delta

## Purpose

Support the registrar in preparing loan agreements and maintaining loan records, including the handling-fee responsibility for ordinary loan arrangements.

## ADDED Requirements

### Requirement: Loan agreement preparation
The system SHALL support the registrar in preparing loan agreements.

#### Scenario: Registrar prepares a loan agreement
- **WHEN** the registrar prepares an agreement for a loan arrangement
- **THEN** the system SHALL support preparation of the agreement.

### Requirement: Loan record maintenance
The system SHALL support the registrar in maintaining loan records.

#### Scenario: Registrar updates a loan record
- **WHEN** the registrar updates information in a loan record
- **THEN** the system SHALL retain the updated information in that record.

### Requirement: Handling fee for ordinary loan arrangements
For ordinary loan arrangements, the system SHALL record that the borrower pays the museum's handling fee.

#### Scenario: Ordinary loan handling fee responsibility
- **WHEN** a loan arrangement is identified as ordinary
- **THEN** the system SHALL record the museum's handling fee as payable by the borrower.
