# loan-decisions Specification

## Purpose

Lets the head of the registrar's office, the loans committee and, for works worth more than €100,000, the director approve or reject each loan request.

## Requirements

### Requirement: Head of the registrar's office decides every loan
The system SHALL let the head of the registrar's office approve or reject every loan request pending a decision, and SHALL record the head's decision. The head's approval SHALL be one of the approvals a loan needs; on its own it SHALL NOT approve the loan.

#### Scenario: Head approves a request
- **GIVEN** a loan request pending a decision that the committee has not yet decided
- **WHEN** the head of the registrar's office approves it
- **THEN** the system records the head's approval
- **AND** the request stays pending a decision

#### Scenario: Head rejects a request
- **GIVEN** a loan request pending a decision
- **WHEN** the head of the registrar's office rejects it
- **THEN** the system records the request as rejected

### Requirement: No one else decides on a loan
The system SHALL let only the head of the registrar's office, committee members on behalf of the committee, and the director, when the loan needs the director's approval, approve or reject a loan request. It SHALL refuse anyone else.

#### Scenario: Another staff member tries to decide
- **GIVEN** a loan request pending a decision
- **WHEN** a registrar's office staff member who is not on the committee tries to approve or reject it
- **THEN** the system refuses the action
- **AND** the request stays pending a decision

### Requirement: The committee decides every loan
The system SHALL let a committee member record the loans committee's approval or rejection of every loan request pending a decision. The committee's approval SHALL be one of the approvals a loan needs.

#### Scenario: Committee approves a request
- **GIVEN** a loan request pending a decision that the head has not yet decided
- **WHEN** a committee member records the committee's approval
- **THEN** the system records the committee's approval
- **AND** the request stays pending a decision

#### Scenario: Committee rejects a request
- **GIVEN** a loan request pending a decision
- **WHEN** a committee member records the committee's rejection
- **THEN** the system records the request as rejected

### Requirement: Director approves loans of works over €100,000
A loan request that names any work worth more than €100,000 SHALL also need the director's approval.

#### Scenario: Loan of a work worth €150,000
- **GIVEN** a loan request naming a work worth €150,000
- **AND** the head and the committee have approved it
- **WHEN** a user looks at the request
- **THEN** the system shows it as pending a decision, awaiting the director

#### Scenario: Loan of a work worth exactly €100,000
- **GIVEN** a loan request whose only work is worth €100,000
- **WHEN** the head and the committee approve it
- **THEN** the system records the request as approved

#### Scenario: Director rejects a valuable loan
- **GIVEN** a loan request naming a work worth €150,000, pending a decision
- **WHEN** the director rejects it
- **THEN** the system records the request as rejected

### Requirement: A loan is approved when all its approvals are given
The system SHALL record a loan request as approved only once every approval it needs is given. A rejection by any of them SHALL reject the request.

#### Scenario: Last approval arrives
- **GIVEN** a loan request naming a work worth €150,000, approved by the committee and the director
- **WHEN** the head of the registrar's office approves it
- **THEN** the system records the request as approved
