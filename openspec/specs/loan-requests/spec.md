# loan-requests Specification

## Purpose

Manages incoming artwork loan requests, review and approval lifecycles, duration limits, single committee-approved extensions, full loan history, and email/calendar deadline linkage.

## Requirements

### Requirement: Loan request registration and advance notice
The system SHALL record incoming loan requests with the borrowing museum, artwork reference, exhibition opening date, and return date, and SHALL validate that requests arrive at least 90 days before the exhibition opening date.

#### Scenario: Accept timely loan request
- **WHEN** a registrar records a loan request submitted 90 or more days before the exhibition opening date
- **THEN** the system stores the request in pending-review status and records the submission timestamp

#### Scenario: Reject late loan request
- **WHEN** a registrar attempts to submit a loan request fewer than 90 days before the exhibition opening date
- **THEN** the system rejects the request and displays an error stating that requests must arrive at least 90 days before the exhibition opening date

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

### Requirement: Maximum loan duration
The system SHALL enforce a maximum initial loan duration of 6 months between the departure or opening period and the scheduled return date.

#### Scenario: Loan within six-month limit
- **WHEN** a loan request specifies a duration of 6 months or less
- **THEN** the system accepts the requested loan dates

#### Scenario: Loan exceeding six-month limit
- **WHEN** a loan request specifies a duration exceeding 6 months
- **THEN** the system rejects the request and reports the 6-month maximum duration limit

### Requirement: Single committee-approved loan extension
The system SHALL allow an active loan to be extended at most once, for up to 3 months, subject to committee approval and a 30-day advance request before the return date.

#### Scenario: Approve a valid first extension
- **GIVEN** an active loan has no previous extensions and an extension of 3 months or less is requested at least 30 days before the return date
- **WHEN** committee approval is recorded
- **THEN** the system updates the loan return date and marks the loan as having used its single allowed extension

#### Scenario: Reject a second extension request
- **GIVEN** an active loan has already been extended once
- **WHEN** a user submits another extension request for the same loan
- **THEN** the system rejects the request and states that only one extension per loan is permitted

#### Scenario: Reject extension exceeding three months
- **GIVEN** an active loan has not been extended yet
- **WHEN** a user submits an extension request extending the return date by more than 3 months
- **THEN** the system rejects the request and states that an extension cannot exceed 3 months

#### Scenario: Reject late extension request
- **GIVEN** an active loan has fewer than 30 days remaining before its scheduled return date
- **WHEN** a user submits an extension request
- **THEN** the system rejects the request and states that extensions must be requested at least 30 days before the return date

#### Scenario: Committee denies an extension request
- **GIVEN** a valid first extension request is pending committee decision
- **WHEN** committee denial is recorded
- **THEN** the system preserves the original return date and records the denial in the loan history

### Requirement: Complete chronological loan history
The system SHALL maintain an immutable chronological history of every loan, including requests, status changes, approvals, extensions, and returns.

#### Scenario: View complete loan history for an artwork
- **WHEN** a registrar staff member or curator opens an artwork's loan history
- **THEN** the system displays all past and active loans and their timestamped lifecycle events in chronological order

### Requirement: Email and calendar system integration
The system SHALL link loan requests to museum email correspondence and synchronize key loan deadlines with the museum calendar system.

#### Scenario: Sync loan deadlines to calendar
- **WHEN** a loan request is registered, approved, or extended
- **THEN** the system creates or updates corresponding calendar entries for the review deadline, departure date, extension deadline, and return date

#### Scenario: Link loan request with email thread
- **WHEN** a registrar associates an incoming borrower email with a loan request
- **THEN** the system stores the reference so users can open the linked correspondence from the loan record

#### Scenario: Handle calendar synchronization failure
- **WHEN** the external calendar service is unavailable during a loan deadline update
- **THEN** the system saves the loan change locally, marks the calendar sync as pending, and warns the user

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

### Requirement: Mandatory exhibition and catalogue credit
The system SHALL record the borrower's obligation to credit the lending museum in both the exhibition and its catalogue for every approved loan.

#### Scenario: Confirm exhibition and catalogue credit obligation
- **GIVEN** a loan is being prepared for dispatch
- **WHEN** the registrar records confirmation of the museum's required credit wording for both the exhibition and the catalogue
- **THEN** the system marks the credit obligation as confirmed on the loan record

#### Scenario: Block dispatch without confirmed museum credit
- **GIVEN** an approved loan does not have confirmed credit wording for both the exhibition and the catalogue (including when only one of the two is confirmed)
- **WHEN** a registrar attempts to mark the artwork as dispatched
- **THEN** the system blocks dispatch and identifies which credit confirmation (exhibition, catalogue, or both) is missing

### Requirement: Photography permission tracking
The system SHALL record explicit photography permission status for each loaned artwork and SHALL default photography to not permitted until explicit permission is logged.

#### Scenario: Record explicit photography permission
- **WHEN** a registrar logs explicit photography permission for a loan including the granting party, timestamp, and any usage scope
- **THEN** the system marks photography as permitted for that loan and records the authorization in loan history

#### Scenario: Photography defaults to not permitted
- **WHEN** a new loan request is created without recorded photography permission
- **THEN** the system sets photography permission status to not permitted

#### Scenario: Revoke previously granted photography permission
- **GIVEN** photography permission was previously logged as permitted for a loan
- **WHEN** a registrar records a revocation of photography permission with a reason
- **THEN** the system updates the status to not permitted and records the revocation in loan history
