# Spec Delta

## ADDED Requirements

### Requirement: Loan requests identify the requested artwork by barcode number
The system SHALL require each loan request to identify the requested artwork by its barcode number.

#### Scenario: Request includes an artwork barcode
- **WHEN** a curator submits a loan request with a valid artwork barcode number
- **THEN** the system records the barcode number as the identification of the requested artwork

#### Scenario: Request omits an artwork barcode
- **WHEN** a curator submits a loan request without an artwork barcode number
- **THEN** the system does not accept the request for processing

### Requirement: Loan requests include the borrower's information
The system SHALL require each loan request to include the borrower's contact information and SHALL allow an optional borrower work ID when the borrower has one.

#### Scenario: Request includes borrower contact information
- **WHEN** a curator submits a loan request with the borrower's name and email address
- **THEN** the system records the borrower contact information with the request

#### Scenario: Request includes an optional borrower work ID
- **WHEN** a borrower who has a work ID submits or is included in a loan request
- **THEN** the system records the work ID with the borrower's information

#### Scenario: Request omits borrower contact information
- **WHEN** a curator submits a loan request without the borrower's name or email address
- **THEN** the system does not accept the request for processing
