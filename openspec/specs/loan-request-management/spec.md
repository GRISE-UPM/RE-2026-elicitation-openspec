# loan-request-management Specification

## Purpose

Supports the registration, review, approval, rejection, and preparation of artwork loan requests received by the museum.

## Requirements

### Requirement: Borrower eligibility

The system SHALL restrict artwork loan approval to museums, foundations, and public institutions.

#### Scenario: Eligible institution requests a loan

- **WHEN** registrar staff review a request from a museum, foundation, or public institution
- **THEN** the system identifies the borrowing institution as eligible for further review

#### Scenario: Ineligible institution requests a loan

- **WHEN** a request from an institution outside the permitted institution types is evaluated
- **THEN** the system identifies the institution as ineligible and prevents loan approval

### Requirement: Loan request registration

The system SHALL allow registrar staff to register artwork loan requests received by email.

#### Scenario: Loan request is registered

- **WHEN** registrar staff register a request with the borrowing institution, requested artwork, and proposed loan period
- **THEN** the system stores the request for review

#### Scenario: Request information is incomplete

- **WHEN** registrar staff attempt to complete registration without the required request information
- **THEN** the system identifies the missing information

### Requirement: Registrar request review

The system SHALL allow registrar staff to record the evaluation of loan requests against museum policies, borrower expertise, feasibility, exhibition scheduling conflicts, and artwork condition.

#### Scenario: Request is reviewed

- **WHEN** registrar staff evaluate a loan request
- **THEN** the system retains the review findings and recommendation

#### Scenario: Review identifies an unsatisfied approval condition

- **WHEN** a review identifies an unresolved violation of the museum's loan approval conditions
- **THEN** the system identifies the outstanding condition before final approval

### Requirement: Consultation records

The system SHALL allow registrar staff to record consultation with the museum director and relevant input from curators and the conservator.

#### Scenario: Consultation information is recorded

- **WHEN** consultation or specialist input is received for a loan request
- **THEN** the system associates that information with the corresponding request

### Requirement: Final loan approval

The system SHALL restrict final approval decisions to the head of the registrar's office.

#### Scenario: Eligible request is approved

- **WHEN** the head of the registrar's office approves an eligible request that satisfies the applicable approval conditions
- **THEN** the system records the approval, approver, and decision outcome

#### Scenario: Request is declined

- **WHEN** the head of the registrar's office declines a loan request
- **THEN** the system records the rejection and its reason

#### Scenario: Unauthorized user attempts approval

- **WHEN** a user without final approval authority attempts to approve a loan
- **THEN** the system prevents the approval

### Requirement: Approval notification

The system SHALL allow registrar staff to record that the borrowing institution has been notified of the approved loan by email.

#### Scenario: Borrowing institution is notified

- **WHEN** registrar staff record an approval notification
- **THEN** the system associates the notification with the approved request

### Requirement: Approved-request preparation

The system SHALL allow registrar staff to initiate loan-document preparation for approved requests.

#### Scenario: Approved request enters preparation

- **WHEN** registrar staff initiate preparation for an approved loan request
- **THEN** the system records that loan agreement and condition report preparation has started

#### Scenario: Unapproved request is selected

- **WHEN** registrar staff attempt to initiate loan preparation for an unapproved request
- **THEN** the system prevents the action
