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

The system SHALL allow registrar staff to register artwork loan requests received by email, including the actual request receipt date and planned exhibition opening date.

#### Scenario: Loan request is registered

- **WHEN** registrar staff register a request with the borrowing institution, requested artwork, proposed loan period, receipt date, and exhibition opening date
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

### Requirement: Loan request notice period

The system SHALL identify whether a loan request was received at least 30 days before the exhibition opening.

#### Scenario: Request satisfies the notice period

- **WHEN** the recorded receipt date is at least 30 days before the exhibition opening
- **THEN** the system identifies the notice-period condition as satisfied

#### Scenario: Request is received too late

- **WHEN** the recorded receipt date is fewer than 30 days before the exhibition opening
- **THEN** the system identifies the request as not satisfying the required notice period

### Requirement: Maximum initial loan period

The system SHALL restrict the initial loan period to a maximum of six months.

#### Scenario: Initial loan period is within the limit

- **WHEN** the proposed initial loan period is six months or less
- **THEN** the system identifies the duration condition as satisfied

#### Scenario: Initial loan period exceeds the limit

- **WHEN** the proposed initial loan period exceeds six months
- **THEN** the system prevents approval of that loan period

### Requirement: Curator loan approval

The system SHALL allow curator approval to be recorded for artwork loan requests.

#### Scenario: Curator approval is recorded

- **WHEN** an authorized user records curator approval
- **THEN** the system associates the approval and curator with the corresponding loan request

### Requirement: Curator condition responsibility

The system SHALL allow the curator responsible for the artwork's condition during a loan to be recorded.

#### Scenario: Responsible curator is recorded

- **WHEN** a curator is assigned responsibility for an artwork during a loan
- **THEN** the system retains that responsibility in the corresponding loan record

### Requirement: High-value artwork approval

The system SHALL support recording the required director approval in addition to committee approval for artworks valued above EUR 100,000.

#### Scenario: High-value artwork approval is incomplete

- **WHEN** approval information is reviewed for an artwork valued above EUR 100,000 and either committee or director approval is missing
- **THEN** the system identifies the outstanding approval

#### Scenario: Required high-value approvals are recorded

- **WHEN** committee and director approvals have been recorded for an artwork valued above EUR 100,000
- **THEN** the system retains both approval decisions
