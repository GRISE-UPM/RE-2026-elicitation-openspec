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
The system SHALL limit the initial duration of an approved incoming or outgoing artwork loan to no more than 3 calendar months from the agreed loan start date, and SHALL limit the total loan duration (including any extension) to no more than 6 calendar months.

#### Scenario: Initial duration is 3 months or less
- **WHEN** an approved loan is scheduled for an initial period of 3 calendar months or less
- **THEN** the system sets the agreed initial return date to the corresponding calendar date 3 months or less after the loan start

#### Scenario: Initial duration exceeds 3 months
- **WHEN** staff attempt to approve or register an initial loan period longer than 3 calendar months
- **THEN** the system rejects the loan period and requires an initial duration of no more than 3 calendar months

#### Scenario: Extension would exceed 6 months total
- **WHEN** authorized staff attempt to extend a loan beyond a total duration of 6 calendar months from the original loan start date
- **THEN** the system rejects the extension and requires a return date no later than 6 calendar months after the original loan start

### Requirement: Loan insurance and transport requirements
The system SHALL require the museum to cover insurance and transport for an approved incoming or outgoing loan, SHALL charge the borrowing institution only the handling fee, and SHALL record the applicable insurance, carrier, and courier evidence.

#### Scenario: Required obligations are recorded
- **WHEN** authorized staff activate an approved loan with museum-covered insurance and transport, the borrower handling fee, and all required evidence recorded
- **THEN** the system activates the loan and retains the obligation and evidence records

#### Scenario: Insurance coverage is missing
- **WHEN** authorized staff attempt to activate an approved loan that requires insurance without museum-covered insurance recorded
- **THEN** the system rejects activation until museum-covered insurance is recorded

#### Scenario: Transport responsibility is missing
- **WHEN** authorized staff attempt to activate an approved loan without museum-covered transport recorded
- **THEN** the system rejects activation until museum-covered transport is recorded

#### Scenario: An unapproved carrier is selected
- **WHEN** staff select a carrier that is not on the museum's approved fine-art carrier list
- **THEN** the system rejects the carrier selection and requires an approved fine-art carrier

#### Scenario: A high-value work lacks a museum courier
- **WHEN** staff attempt to activate a loan for a work worth more than EUR 100,000 without a museum courier assigned
- **THEN** the system rejects activation until a museum courier is assigned

#### Scenario: A high-value work has a museum courier
- **WHEN** staff activate a loan for a work worth more than EUR 100,000 with a museum courier assigned
- **THEN** the system accepts the activation and retains the courier assignment

#### Scenario: A low-value work travels without insurance
- **WHEN** staff activate a loan for a work worth less than EUR 10,000 without insurance
- **THEN** the system accepts the activation and records that insurance was not required

#### Scenario: A work at the insurance threshold requires insurance
- **WHEN** staff attempt to activate a loan for a work worth EUR 10,000 or more without insurance
- **THEN** the system rejects activation until insurance is recorded

### Requirement: Incoming and outgoing loan direction
The system SHALL distinguish incoming loans from outgoing loans and SHALL apply the same lifecycle controls to both directions.

#### Scenario: Staff registers an outgoing loan
- **WHEN** authorized staff register a loan in which the museum lends an artwork to another institution
- **THEN** the system records the loan as outgoing and associates the external institution as the borrower

#### Scenario: Staff registers an incoming loan
- **WHEN** authorized staff register a loan in which the museum borrows an artwork from another institution
- **THEN** the system records the loan as incoming and associates the museum as the borrower

### Requirement: Loan eligibility exclusions
The system SHALL reject a loan request for a work classified by the museum as most fragile or most valuable.

#### Scenario: A fragile work is requested
- **WHEN** authorized staff request a loan for a work classified as most fragile
- **THEN** the system rejects the request and identifies the exclusion

#### Scenario: A valuable work is requested
- **WHEN** authorized staff request a loan for a work classified as most valuable
- **THEN** the system rejects the request and identifies the exclusion

### Requirement: Regional heritage authorization
The system SHALL require recorded authorization under regional heritage law before a work leaves the region.

#### Scenario: Authorization is recorded
- **WHEN** authorized staff record valid regional heritage authorization for a loan
- **THEN** the system accepts the authorization and associates it with the loan

#### Scenario: Authorization is missing
- **WHEN** staff attempt to activate a loan that leaves the region without recorded regional heritage authorization
- **THEN** the system rejects activation until valid authorization is recorded

### Requirement: Borrower-provided insured value and certificate
The system SHALL require the borrower to provide the insured value and an insurance certificate naming the museum as beneficiary whenever insurance is required.

#### Scenario: Required insurance evidence is provided
- **WHEN** a borrower provides the insured value and an insurance certificate naming the museum as beneficiary for an insured loan
- **THEN** the system accepts the evidence and associates it with the loan

#### Scenario: Insurance certificate omits the museum
- **WHEN** a borrower provides an insurance certificate that does not name the museum as beneficiary
- **THEN** the system rejects the certificate and requires the museum to be named as beneficiary

#### Scenario: Insured value is missing
- **WHEN** staff attempt to activate an insured loan without the borrower-provided insured value
- **THEN** the system rejects activation until the insured value is provided

### Requirement: Borrower personal data protection
The system SHALL limit borrower personal data to the identity and contact details needed for the loan, restrict access to authorized staff, and retain it only for the configured loan-data period.

#### Scenario: Authorized staff view borrower data
- **WHEN** authorized staff view a loan that requires borrower contact
- **THEN** the system displays only the borrower identity and contact details needed for that loan

#### Scenario: Unauthorized user accesses borrower data
- **WHEN** a user without loan administration permission attempts to view borrower personal data
- **THEN** the system denies access and does not disclose the data

#### Scenario: Loan-data retention expires
- **WHEN** the configured loan-data retention period ends
- **THEN** the system removes or anonymizes borrower personal data while preserving non-personal loan history

### Requirement: Required loan paperwork
The system SHALL track the loan agreement, condition report, insurance certificate when required, and barcode label for every loan.

#### Scenario: All required paperwork is complete
- **WHEN** authorized staff complete the loan agreement, condition report, required insurance certificate, and barcode label
- **THEN** the system marks the loan paperwork complete

#### Scenario: Required paperwork is incomplete
- **WHEN** authorized staff view or attempt to activate a loan with one or more required paperwork items missing
- **THEN** the system identifies each missing item and prevents activation until the item is complete

#### Scenario: Insurance certificate is not required
- **WHEN** a loan is for a work worth less than EUR 10,000 and the system records insurance as not required
- **THEN** the system excludes the insurance certificate from the required-paperwork list

### Requirement: Per-loan status reports
The system SHALL provide an authorized staff member with a current status report for each loan.

#### Scenario: Staff requests a loan status report
- **WHEN** authorized staff request the status report for a current or historical loan
- **THEN** the system displays the loan direction, current status, dates, borrower, eligibility, authorization, insurance, transport, paperwork, courier, and return information available for that loan

### Requirement: Current-loans dashboard
The system SHALL provide authorized staff with a dashboard of current loans and their status.

#### Scenario: Staff opens the current-loans dashboard
- **WHEN** authorized staff open the dashboard
- **THEN** the system lists all active and overdue loans with direction, borrower, artwork, current status, agreed return date, and incomplete required paperwork

#### Scenario: A loan is no longer current
- **WHEN** a loan is recorded as returned or cancelled
- **THEN** the system removes it from the current-loans dashboard while retaining it in loan history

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
