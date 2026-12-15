# loan-lifecycle Specification

## Purpose

Lets the registrar register loans of the museum's artworks to other institutions and follow each loan through its steps, from the borrower's request to the return of the artworks.

## Requirements

### Requirement: Register a loan request
The system SHALL let the registrar register a loan request, recording the borrowing institution (a museum or a foundation), the exhibition for which the loan is requested, and the requested artworks.

#### Scenario: New request registered
- **WHEN** the registrar registers a request from a borrowing institution for one or more artworks for an exhibition
- **THEN** the system creates a loan in the step "request from the borrower"

### Requirement: Fixed sequence of loan steps
The system SHALL make every loan go through these steps in this order: request from the borrower, approval, insurance, loan agreement, condition report, shipment, return.

#### Scenario: Loan moves to the next step
- **GIVEN** a loan is in the step "insurance"
- **WHEN** the registrar marks that step as completed
- **THEN** the loan moves to the step "loan agreement"

#### Scenario: A step cannot be skipped
- **GIVEN** a loan is in the step "approval"
- **WHEN** the registrar tries to move it directly to "shipment"
- **THEN** the system refuses and tells the registrar which step is pending

### Requirement: Current step of each loan
The system SHALL show, for every loan, the step it is in.

#### Scenario: Registrar consults a loan
- **WHEN** the registrar opens a loan
- **THEN** the system shows its current step and the steps already completed

### Requirement: Loans in progress
The system SHALL list all the loans whose step "return" has not been completed, with their borrowing institution, requested artworks and current step.

#### Scenario: Several loans at the same time
- **GIVEN** three loans are in progress in different steps
- **WHEN** the registrar asks for the loans in progress
- **THEN** the system lists the three loans with their borrowing institutions, artworks and current steps
