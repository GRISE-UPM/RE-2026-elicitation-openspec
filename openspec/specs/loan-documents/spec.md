# loan-documents Specification

## Purpose

Provides a central way to keep loan documents and retrieve them in association with the loan they concern.

## Requirements

### Requirement: Loan documents can be stored and retrieved with their loan
The system SHALL store and make retrievable documents and supporting information associated with a loan, including loan agreements, condition reports, photographs, and special handling information.

#### Scenario: Loan materials are stored
- **WHEN** loan materials are added for a loan
- **THEN** the system stores them in association with that loan

#### Scenario: Loan materials are retrieved
- **WHEN** stored materials are requested for a loan
- **THEN** the system makes the materials associated with that loan retrievable

### Requirement: Borrower facility reports document climate control and security
The system SHALL store borrower facility reports that document the borrowing venue's climate control and security.

#### Scenario: Facility report is stored
- **WHEN** a borrower facility report documenting the venue's climate control and security is added for a loan
- **THEN** the system stores the report in association with that loan
