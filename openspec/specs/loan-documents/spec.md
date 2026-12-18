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

### Requirement: Conservator prepares a pre-shipment condition report with photographs
The system SHALL require the conservator to prepare a condition report with photographs before the artwork is shipped.

#### Scenario: Pre-shipment report is prepared
- **WHEN** the conservator prepares the artwork's condition report before shipment
- **THEN** the system stores the report and its photographs in association with the loan

### Requirement: Borrower prepares an arrival condition report with photographs
The system SHALL require the borrower to prepare a condition report with photographs when the artwork arrives.

#### Scenario: Arrival report is prepared
- **WHEN** the borrower prepares the arrival condition report
- **THEN** the system stores the report and its photographs in association with the loan

### Requirement: Conservator compares a returned artwork with the pre-shipment report
The system SHALL support the conservator comparing the returned artwork with the pre-shipment condition report.

#### Scenario: Returned artwork is compared
- **WHEN** the artwork is returned and the conservator performs the comparison
- **THEN** the system makes the pre-shipment report and photographs available to the conservator for comparison

#### Scenario: No separate return report is assumed
- **WHEN** the returned artwork is compared
- **THEN** the comparison uses the pre-shipment condition report and does not require a separate return report

### Requirement: Condition reports are part of the loan agreement
The system SHALL associate condition reports with the loan agreement.

#### Scenario: Loan agreement is recorded
- **WHEN** a condition report is created for a loan
- **THEN** the system associates the report with that loan's agreement
