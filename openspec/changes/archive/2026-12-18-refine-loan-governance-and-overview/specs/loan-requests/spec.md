# Spec Delta

## ADDED Requirements

### Requirement: Eligible borrower institutions
The system SHALL restrict artwork loan requests exclusively to borrowing institutions classified as a museum, a foundation, or a public institution.

#### Scenario: Accept request from eligible institution type
- **WHEN** a registrar registers a loan request from a borrower classified as a museum, foundation, or public institution
- **THEN** the system accepts the borrowing institution on the loan request

#### Scenario: Reject request from ineligible borrower
- **WHEN** a registrar attempts to register a loan request from a private individual or commercial entity outside the eligible categories
- **THEN** the system rejects the request and states that works are lent only to museums, foundations, and public institutions

### Requirement: Late return daily fee
The system SHALL charge a late-return fee of €100 for each calendar day an artwork is returned past its scheduled return date.

#### Scenario: Calculate late fee for overdue return
- **GIVEN** an active loan has a scheduled return date that has passed without an approved extension
- **WHEN** the artwork is returned 4 calendar days after the scheduled return date
- **THEN** the system records a late-return fee of €400 on the loan record and reports the fee to the accounting system

#### Scenario: No fee for on-time return
- **WHEN** an artwork is returned on or before its effective scheduled return date (including any committee-approved extension)
- **THEN** the system records a late-return fee of €0

### Requirement: Loan overview list
The system SHALL display an overview list of all loans showing at least the borrowing institution's name, the artwork's title, and the scheduled return date.

#### Scenario: View overview list of all loans
- **WHEN** an authenticated museum user opens the loan overview list
- **THEN** the system displays every loan with its borrower name, artwork title, and effective scheduled return date

#### Scenario: Display empty overview state
- **GIVEN** no loans are currently recorded in the system
- **WHEN** an authenticated museum user opens the loan overview list
- **THEN** the system displays an empty-state message indicating there are no recorded loans

## MODIFIED Requirements

### Requirement: Loan request review and approval
The system SHALL track a 60-day review period for each loan request and SHALL require approval decisions to be recorded by the head of the registrar's office.

#### Scenario: Approve a reviewed loan request
- **GIVEN** a loan request is in pending-review status
- **WHEN** the head of the registrar's office records an approval decision
- **THEN** the system transitions the loan to approved status and logs the approver and timestamp

#### Scenario: Block approval by unauthorized user
- **GIVEN** a loan request is in pending-review status
- **WHEN** a user other than the head of the registrar's office attempts to approve the loan without an audited director override
- **THEN** the system rejects the approval and states that approval requires the head of the registrar's office

#### Scenario: Reject a reviewed loan request
- **GIVEN** a loan request is in pending-review status
- **WHEN** the head of the registrar's office records a rejection decision with a reason
- **THEN** the system transitions the loan to rejected status and retains the request in loan history

#### Scenario: Alert when 60-day review window approaches or is exceeded
- **GIVEN** a loan request remains in pending-review status
- **WHEN** 60 calendar days elapse from the submission timestamp without an approval or rejection decision
- **THEN** the system flags the request as overdue for review and notifies the registrar's office
