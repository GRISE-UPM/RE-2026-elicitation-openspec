# loan-requests Specification

## Purpose

Lets borrowing institutions ask the Riverside Regional Museum to lend works of its collection, enforces the museum's lending rules on those requests, and lets the loans committee approve or refuse each one, with the director's approval also needed for a work insured for more than one hundred thousand euros.

## Requirements

### Requirement: Borrowing institution submits a loan request
The system SHALL allow a borrowing institution to submit a loan request for works of the museum's collection. The request SHALL identify each work requested by its inventory (barcode) number and SHALL state the opening date of the exhibition, the loan period and the return date. A submitted request that satisfies the lending rules SHALL be recorded as pending a decision.

#### Scenario: Valid loan request is submitted
- **GIVEN** a museum that plans an exhibition opening in 120 days
- **WHEN** it submits a loan request for a work of the collection with a loan period of four months
- **THEN** the request is recorded with the status "pending"
- **AND** the request appears among the requests awaiting a decision by the loans committee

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
The system SHALL flag as late every loan request that arrives less than ninety days before the opening of the exhibition. A late request SHALL still be recorded as pending, so the loans committee can check whether the exhibition can be prepared in time.

#### Scenario: Request arrives exactly ninety days before the opening
- **GIVEN** an exhibition that opens on 1 June
- **WHEN** an eligible institution submits a loan request on 3 March
- **THEN** the request is recorded with the status "pending"
- **AND** it is not flagged as late

#### Scenario: Request arrives less than ninety days before the opening
- **GIVEN** an exhibition that opens on 1 June
- **WHEN** an eligible institution submits a loan request on 15 April
- **THEN** the request is recorded with the status "pending"
- **AND** it is flagged as late for the loans committee
- **AND** the borrower is told that requests should arrive at least ninety days before the opening

#### Scenario: Request arrives exactly thirty days before the opening
- **GIVEN** an exhibition that opens on 1 June
- **WHEN** an eligible institution submits a loan request on 2 May
- **THEN** the request is recorded with the status "pending"
- **AND** it is flagged as late for the loans committee

#### Scenario: Request arrives less than thirty days before the opening
- **GIVEN** an exhibition that opens on 1 June
- **WHEN** an eligible institution submits a loan request on 15 May
- **THEN** the request is recorded with the status "pending"
- **AND** it is flagged as late for the loans committee
- **AND** the borrower is told that requests should arrive at least ninety days before the opening

### Requirement: Maximum loan duration
The system SHALL accept a loan request only if the requested loan period lasts six months or less. A request for a longer period SHALL NOT be recorded as pending, and the borrower SHALL be told that a loan lasts six months at most.

#### Scenario: Loan period of exactly six months
- **WHEN** an eligible institution requests a loan from 1 March to 1 September
- **THEN** the request is recorded with the status "pending"

#### Scenario: Loan period longer than six months
- **WHEN** an eligible institution requests a loan from 1 March to 15 September
- **THEN** the request is not recorded as pending
- **AND** the borrower is told that a loan lasts six months at most

### Requirement: Loans committee approves a request
The system SHALL allow only the loans committee to approve a pending loan request. No single member of the museum's staff, including the head of the registrar's office, SHALL approve a request alone. A request approved by the loans committee SHALL have the status "approved", unless it also needs the director's approval.

#### Scenario: Loans committee approves a pending request
- **GIVEN** a pending loan request whose works are all insured for one hundred thousand euros or less
- **WHEN** the loans committee approves it
- **THEN** the request has the status "approved"
- **AND** it no longer appears among the requests awaiting a decision

#### Scenario: Head of the registrar's office tries to approve a request alone
- **GIVEN** a pending loan request
- **WHEN** the head of the registrar's office tries to approve it
- **THEN** the request stays pending
- **AND** the head of the registrar's office is told that the loans committee decides on loan requests

#### Scenario: Curator tries to approve a request
- **GIVEN** a pending loan request
- **WHEN** a curator tries to approve it
- **THEN** the request stays pending
- **AND** the curator is told that the loans committee decides on loan requests

### Requirement: Loans committee refuses a request
The system SHALL allow only the loans committee to refuse a pending loan request. A refused request SHALL have the status "refused".

#### Scenario: Loans committee refuses a pending request
- **GIVEN** a pending loan request
- **WHEN** the loans committee refuses it
- **THEN** the request has the status "refused"
- **AND** it no longer appears among the requests awaiting a decision

#### Scenario: Head of the registrar's office tries to refuse a request alone
- **GIVEN** a pending loan request
- **WHEN** the head of the registrar's office tries to refuse it
- **THEN** the request stays pending
- **AND** the head of the registrar's office is told that the loans committee decides on loan requests

### Requirement: Director also approves the loan of a work insured for more than one hundred thousand euros
The system SHALL give the status "approved" to a loan request that includes a work whose insured value is more than one hundred thousand euros only when both the loans committee and the director have approved it. Until both have approved it, the request SHALL stay pending. Only the director SHALL give the director's approval.

#### Scenario: Committee approves a request with a work above one hundred thousand euros
- **GIVEN** a pending loan request that includes work 2024.017 with an insured value of 150,000 euros
- **AND** the director has not approved it
- **WHEN** the loans committee approves it
- **THEN** the request stays pending until the director approves it

#### Scenario: Committee and director both approve the request
- **GIVEN** a pending loan request that includes work 2024.017 with an insured value of 150,000 euros
- **AND** the loans committee has approved it
- **WHEN** the director approves it
- **THEN** the request has the status "approved"

#### Scenario: Work insured for exactly one hundred thousand euros
- **GIVEN** a pending loan request whose most valuable work has an insured value of 100,000 euros
- **WHEN** the loans committee approves it
- **THEN** the request has the status "approved" without the director's approval

#### Scenario: Committee refuses a request with a work above one hundred thousand euros
- **GIVEN** a pending loan request that includes work 2024.017 with an insured value of 150,000 euros
- **WHEN** the loans committee refuses it
- **THEN** the request has the status "refused"

#### Scenario: Someone other than the director tries to give the director's approval
- **GIVEN** a pending loan request that includes work 2024.017 with an insured value of 150,000 euros
- **AND** the loans committee has approved it
- **WHEN** the head of the registrar's office tries to give the director's approval
- **THEN** the request stays pending
- **AND** the head of the registrar's office is told that only the director approves the loan of a work insured for more than one hundred thousand euros
