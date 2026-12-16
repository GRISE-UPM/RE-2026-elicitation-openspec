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
