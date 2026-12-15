# loan-request-management Specification

## Purpose

Enables the registrar's office to register and consult artwork loan requests with the required request information.

## Requirements

### Requirement: Register artwork loan request

The system SHALL allow the registrar's office to record an artwork loan request containing the artwork barcode number, borrower name, borrower contact information, loan dates, and expected return date.

#### Scenario: Registrar records a complete loan request

- **WHEN** the registrar submits a loan request with the artwork barcode number, borrower name, borrower contact information, loan dates, and expected return date
- **THEN** the system SHALL record the loan request with all submitted information

### Requirement: Consult artwork loan requests

The system SHALL allow the registrar's office to consult recorded artwork loan requests.

#### Scenario: Registrar consults a recorded loan request

- **WHEN** the registrar selects or searches for a recorded artwork loan request
- **THEN** the system SHALL present the recorded artwork barcode number, borrower name, borrower contact information, loan dates, and expected return date
