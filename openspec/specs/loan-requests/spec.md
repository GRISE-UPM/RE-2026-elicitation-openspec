# loan-requests Specification

## Purpose

Allows eligible borrowing institutions to submit artwork loan requests, ensures requests meet the stated notice period, and routes them for approval with agreement numbers assigned upon approval.

## Requirements

### Requirement: Only eligible institutions can submit loan requests
The system SHALL allow museums, foundations, and public institutions to submit artwork loan requests and SHALL prevent other organization types from submitting them.

#### Scenario: Eligible institution submits a request
- **WHEN** a museum, foundation, or public institution submits an artwork loan request
- **THEN** the system accepts the request for processing

#### Scenario: Ineligible organization submits a request
- **WHEN** an organization other than a museum, foundation, or public institution attempts to submit an artwork loan request
- **THEN** the system does not accept the request

### Requirement: Requests meet the exhibition notice period
The system SHALL record the exhibition opening date for each loan request and accept the request only if it arrives at least 30 days before that date.

#### Scenario: Request arrives at least 30 days before opening
- **GIVEN** the request arrives 30 or more days before the recorded exhibition opening date
- **WHEN** the request is submitted
- **THEN** the system accepts it for processing

#### Scenario: Request arrives less than 30 days before opening
- **GIVEN** the request would arrive less than 30 days before the recorded exhibition opening date
- **WHEN** the request is submitted
- **THEN** the system does not accept it

### Requirement: Every loan request is routed to the head of the registrar's office
The system SHALL route every submitted loan request to the head of the registrar's office for approval.

#### Scenario: Submitted request is routed for approval
- **WHEN** an eligible loan request is accepted
- **THEN** the system routes it to the head of the registrar's office for approval

### Requirement: Approved requests receive a loan agreement number
The system SHALL assign a loan agreement number to each loan request when it is approved.

#### Scenario: Request is approved
- **WHEN** the head of the registrar's office approves a loan request
- **THEN** the system assigns a loan agreement number to that request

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
