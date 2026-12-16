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
