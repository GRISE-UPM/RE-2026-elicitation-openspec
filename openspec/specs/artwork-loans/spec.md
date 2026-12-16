# artwork-loans Specification

## Purpose

The artwork-loans capability gives museum staff a controlled workflow to register outgoing artwork loan requests, determine whether the requesting institution and timing are eligible, review the request, track the review period, and obtain the registrar head's final decision.

## Requirements

### Requirement: Eligible institution types
The system SHALL accept outgoing loan requests only from museums, foundations, or public institutions and SHALL retain the institution's identity and type with the request.

#### Scenario: Eligible institution submits a request
- **WHEN** authorized museum staff register a complete outgoing loan request from a museum, foundation, or public institution
- **THEN** the system accepts the request and associates the institution identity and institution type with it

#### Scenario: Ineligible institution submits a request
- **WHEN** authorized museum staff attempt to register a request from an institution that is not a museum, foundation, or public institution
- **THEN** the system rejects the request and does not create an outgoing loan request

### Requirement: Submission lead time
The system SHALL accept a loan request only when it arrives at least 90 calendar days before the exhibition opening date.

#### Scenario: Request meets the deadline
- **WHEN** authorized museum staff register a complete request received at least 90 calendar days before the exhibition opening
- **THEN** the system accepts the request for staff review

#### Scenario: Request misses the deadline
- **WHEN** authorized museum staff attempt to register a complete request received fewer than 90 calendar days before the exhibition opening
- **THEN** the system rejects the submission and provides the minimum submission deadline

### Requirement: Staff registration and review
Museum staff SHALL be able to register submitted outgoing loan requests, retrieve them for review, and record a complete review outcome.

#### Scenario: Staff registers a submitted request
- **WHEN** authorized museum staff register an eligible request
- **THEN** the system makes the request available in the staff review queue and records the staff registration action

#### Scenario: Staff records a review outcome
- **WHEN** authorized museum staff finish reviewing a complete request
- **THEN** the system records the review outcome and the reviewing staff member

### Requirement: Sixty-day review period
The system SHALL start and track a 60-calendar-day review period when staff begin reviewing a complete request.

#### Scenario: Review begins
- **WHEN** authorized staff mark a complete request as under review
- **THEN** the system records the review start time and calculates the 60-calendar-day review deadline

#### Scenario: Review remains open
- **WHEN** a tracked review is within 60 calendar days of its start time
- **THEN** the system keeps the request in the active review workflow

### Requirement: Final registrar approval
The head of the registrar's office SHALL make the final approval decision, and the system SHALL prevent unauthorized users from recording final approval or rejection.

#### Scenario: Registrar head approves
- **WHEN** the head of the registrar's office selects approval for a registered request
- **THEN** the system records the request as approved and records the approving role and decision time

#### Scenario: Registrar head rejects
- **WHEN** the head of the registrar's office selects rejection for a registered request
- **THEN** the system records the request as rejected and records the decision and decision time

#### Scenario: Unauthorized final decision
- **WHEN** a user who is not the head of the registrar's office attempts to make the final decision
- **THEN** the system rejects the attempt and leaves the final decision unchanged

### Requirement: Loan request decision records
The system SHALL retain submission, eligibility, review, and final decision information for each outgoing loan request.

#### Scenario: Staff inspects a request history
- **WHEN** authorized museum staff view a registered outgoing loan request
- **THEN** the system displays its institution, artwork, arrival date, exhibition opening date, review status, review period deadline, and final decision where available

### Requirement: Initial loan duration
The system SHALL limit the initial duration of an approved outgoing artwork loan to no more than 3 calendar months from the agreed loan start date.

#### Scenario: Initial duration is 3 months or less
- **WHEN** an approved loan is scheduled for an initial period of 3 calendar months or less
- **THEN** the system sets the agreed initial return date to the corresponding calendar date 3 months or less after the loan start

#### Scenario: Initial duration exceeds 3 months
- **WHEN** staff attempt to approve or register an initial loan period longer than 3 calendar months
- **THEN** the system rejects the loan period and requires an initial duration of no more than 3 calendar months

### Requirement: Loan insurance and transport requirements
The system SHALL require wall-to-wall insurance coverage for the loan period and SHALL record that transport is arranged by the borrowing institution.

#### Scenario: Required obligations are recorded
- **WHEN** authorized staff activate an approved loan with wall-to-wall insurance and borrower-arranged transport recorded
- **THEN** the system activates the loan and retains both obligation records

#### Scenario: Insurance coverage is missing
- **WHEN** authorized staff attempt to activate an approved loan without wall-to-wall insurance coverage
- **THEN** the system rejects activation until wall-to-wall insurance is recorded

#### Scenario: Transport responsibility is missing
- **WHEN** authorized staff attempt to activate an approved loan without borrower-arranged transport recorded
- **THEN** the system rejects activation until the borrowing institution's transport responsibility is recorded

### Requirement: Committee-approved loan extension
The system SHALL allow exactly one committee-approved extension of up to 3 calendar months for an approved loan, including when the request or decision occurs after the original return date.

#### Scenario: Committee approves a pre-return extension
- **WHEN** the committee approves a 3-calendar-month-or-less extension before the original return date and the loan has no previous extension
- **THEN** the system updates the agreed return date and records the committee decision

#### Scenario: Committee approves an overdue extension
- **WHEN** the committee approves an extension after the original return date and the loan has no previous extension
- **THEN** the system updates the agreed return date, records the committee decision and approval date, and ends new late-fee accrual prospectively as specified by the return date rules

#### Scenario: A second extension is requested
- **WHEN** the committee or staff attempt to grant a second extension to the same loan
- **THEN** the system rejects the extension and leaves the existing agreed return date unchanged

#### Scenario: Extension exceeds 3 months
- **WHEN** a committee or staff member attempts to approve an extension longer than 3 calendar months
- **THEN** the system rejects the extension and does not change the agreed return date

### Requirement: Late return fee
The system SHALL charge EUR 100 for every calendar day an approved loan remains unreturned after the agreed return date.

#### Scenario: Loan remains overdue
- **WHEN** an approved loan has not been recorded as returned and the current museum calendar date is after the agreed return date
- **THEN** the system calculates EUR 100 for each elapsed calendar day after the agreed return date

#### Scenario: Loan is returned on time
- **WHEN** an approved loan is recorded as returned on or before the agreed return date
- **THEN** the system calculates no late return fee

#### Scenario: Loan is returned after its due date
- **WHEN** an approved loan is recorded as returned after the agreed return date
- **THEN** the system preserves the daily late fee calculated through the actual return date

### Requirement: Loan return and history
The system SHALL retain a historical record of every approved or historical outgoing loan, including dates, insurance, transport responsibility, extension decisions, actual return, and late fees.

#### Scenario: Staff records a return
- **WHEN** authorized museum staff record the actual return date for an approved loan
- **THEN** the system marks the loan returned and preserves the actual return date and final fee information in history

#### Scenario: Staff reviews historical loans
- **WHEN** authorized museum staff view a completed or overdue loan
- **THEN** the system displays the original duration, agreed return date, insurance coverage, transport responsibility, extensions, actual return date, and late fee history
