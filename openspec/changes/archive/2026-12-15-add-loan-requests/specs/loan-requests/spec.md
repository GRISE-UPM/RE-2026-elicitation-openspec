# Spec Delta

## Purpose

Lets borrowing institutions ask the Riverside Regional Museum to lend works of its collection, enforces the museum's lending rules on those requests, and lets the head of the registrar's office approve or refuse each one.

## ADDED Requirements

### Requirement: Borrowing institution submits a loan request
The system SHALL allow a borrowing institution to submit a loan request for works of the museum's collection. The request SHALL identify each work requested by its inventory (barcode) number and SHALL state the opening date of the exhibition, the loan period and the return date. A submitted request that satisfies the lending rules SHALL be recorded as pending a decision.

#### Scenario: Valid loan request is submitted
- **GIVEN** a museum that plans an exhibition opening in 60 days
- **WHEN** it submits a loan request for a work of the collection with a loan period of four months
- **THEN** the request is recorded with the status "pending"
- **AND** the request appears among the requests awaiting a decision by the head of the registrar's office

#### Scenario: Request without a return date
- **WHEN** a borrowing institution submits a loan request that does not state the return date
- **THEN** the request is not recorded
- **AND** the borrower is told that the return date is missing

### Requirement: Only eligible institutions can borrow
The system SHALL accept loan requests only from museums, foundations and public institutions. A request from any other kind of institution SHALL NOT be recorded as pending, and the borrower SHALL be told that its kind of institution cannot borrow works.

#### Scenario: Museum submits a request
- **WHEN** a museum submits a loan request that satisfies the other lending rules
- **THEN** the request is recorded with the status "pending"

#### Scenario: Foundation submits a request
- **WHEN** a foundation submits a loan request that satisfies the other lending rules
- **THEN** the request is recorded with the status "pending"

#### Scenario: Public institution submits a request
- **WHEN** a public institution submits a loan request that satisfies the other lending rules
- **THEN** the request is recorded with the status "pending"

#### Scenario: Private company submits a request
- **WHEN** a private company submits a loan request
- **THEN** the request is not recorded as pending
- **AND** the borrower is told that only museums, foundations and public institutions can borrow works

### Requirement: Late requests are flagged
The system SHALL flag as late every loan request that arrives less than thirty days before the opening of the exhibition. A late request SHALL still be recorded as pending, so the head of the registrar's office can check whether the exhibition can be prepared in time.

#### Scenario: Request arrives exactly thirty days before the opening
- **GIVEN** an exhibition that opens on 1 March
- **WHEN** an eligible institution submits a loan request on 30 January
- **THEN** the request is recorded with the status "pending"
- **AND** it is not flagged as late

#### Scenario: Request arrives less than thirty days before the opening
- **GIVEN** an exhibition that opens on 1 March
- **WHEN** an eligible institution submits a loan request on 15 February
- **THEN** the request is recorded with the status "pending"
- **AND** it is flagged as late for the head of the registrar's office
- **AND** the borrower is told that requests should arrive at least thirty days before the opening

### Requirement: Maximum loan duration
The system SHALL accept a loan request only if the requested loan period lasts six months or less. A request for a longer period SHALL NOT be recorded as pending, and the borrower SHALL be told that a loan lasts six months at most.

#### Scenario: Loan period of exactly six months
- **WHEN** an eligible institution requests a loan from 1 March to 1 September
- **THEN** the request is recorded with the status "pending"

#### Scenario: Loan period longer than six months
- **WHEN** an eligible institution requests a loan from 1 March to 15 September
- **THEN** the request is not recorded as pending
- **AND** the borrower is told that a loan lasts six months at most

### Requirement: Head of the registrar's office approves a request
The system SHALL allow only the head of the registrar's office to approve a pending loan request. An approved request SHALL have the status "approved".

#### Scenario: Pending request is approved
- **GIVEN** a pending loan request
- **WHEN** the head of the registrar's office approves it
- **THEN** the request has the status "approved"
- **AND** it no longer appears among the requests awaiting a decision

#### Scenario: Another staff member tries to approve a request
- **GIVEN** a pending loan request
- **WHEN** a curator tries to approve it
- **THEN** the request stays pending
- **AND** the curator is told that only the head of the registrar's office decides on loan requests

### Requirement: Head of the registrar's office refuses a request
The system SHALL allow only the head of the registrar's office to refuse a pending loan request. A refused request SHALL have the status "refused".

#### Scenario: Pending request is refused
- **GIVEN** a pending loan request
- **WHEN** the head of the registrar's office refuses it
- **THEN** the request has the status "refused"
- **AND** it no longer appears among the requests awaiting a decision
