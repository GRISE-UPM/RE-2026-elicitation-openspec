# Spec Delta

## Purpose

Provides a controlled process for receiving and evaluating artwork loan requests from eligible borrowing institutions and preparing approved loans.

## ADDED Requirements

### Requirement: Borrower eligibility
The system SHALL accept loan requests only from museums, foundations, and public institutions.

#### Scenario: Eligible institution submits a request
- **WHEN** a museum, foundation, or public institution submits a loan request
- **THEN** the system accepts the request for registrar review

#### Scenario: Ineligible institution submits a request
- **WHEN** an institution outside the eligible institution types submits a loan request
- **THEN** the system rejects the request and identifies the eligibility requirement

### Requirement: Loan request receipt
The system SHALL record a borrowing institution's artwork loan request and its requested loan details.

#### Scenario: Complete request is received
- **WHEN** an eligible institution submits the requested artwork, borrowing institution, and loan period
- **THEN** the system creates a loan request in pending-review status

#### Scenario: Request details are incomplete
- **WHEN** an eligible institution submits a request missing required loan details
- **THEN** the system rejects the submission and identifies the missing information

### Requirement: Registrar request review
The system SHALL require registrar staff to review every pending loan request against museum policies, borrower expertise, feasibility, conflicting exhibitions, and artwork condition.

#### Scenario: Request passes registrar review
- **WHEN** registrar staff complete a review and record a recommendation based on all required review factors
- **THEN** the system retains the review and advances the request to final approval

#### Scenario: Registrar review omits a required factor
- **WHEN** registrar staff attempt to complete review without recording consideration of every required factor
- **THEN** the system rejects the review completion and identifies the omitted factor

### Requirement: Head-of-registrar final approval
The head of the registrar's office SHALL make the final approval decision after consultation with the director and consideration of curator and conservator input.

#### Scenario: Approved request is finalized
- **WHEN** the head of the registrar's office records approval after consulting the director and considering curator and conservator input
- **THEN** the system marks the request approved and records the approver and decision

#### Scenario: Request is declined
- **WHEN** the head of the registrar's office records a decline
- **THEN** the system marks the request declined and retains the decision outcome

#### Scenario: Approval lacks required consultation
- **WHEN** the head of the registrar's office attempts approval without the required director consultation or specialist input
- **THEN** the system rejects the approval and identifies the missing consultation or input

### Requirement: Approved-request preparation
The system SHALL move an approved loan request into loan-document preparation.

#### Scenario: Approved request reaches preparation
- **WHEN** a loan request is marked approved
- **THEN** the system creates or exposes a preparation stage for the approved loan documentation

#### Scenario: Unapproved request reaches preparation
- **WHEN** a pending or declined request is selected for loan-document preparation
- **THEN** the system rejects the action and requires an approved request
