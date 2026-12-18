# loan-request-management Specification

## Purpose

Support recording, timing, review, approval, and overlap handling for artwork loan requests received by the registrar's office.

## Requirements

### Requirement: Loan requests capture exhibition and artwork details
The system SHALL support recording loan requests received by email or online form, including exhibition details, requested artworks, and requested borrowing dates.

#### Scenario: Request received by email
- **WHEN** a loan request received by email is entered into the system
- **THEN** the system SHALL store the exhibition details, requested artworks, and requested borrowing dates.

#### Scenario: Request received through an online form
- **WHEN** a loan request received through an online form is recorded
- **THEN** the system SHALL store the exhibition details, requested artworks, and requested borrowing dates.

### Requirement: Borrower facility report
The borrower SHALL provide a facility report demonstrating that its exhibition rooms have climate control and security. The system SHALL support recording the facility report.

#### Scenario: Borrower provides a facility report
- **WHEN** a borrower provides a facility report demonstrating climate control and security in its exhibition rooms
- **THEN** the system SHALL allow the report to be recorded and associated with the corresponding borrower and loan request.

#### Scenario: Facility report is missing
- **WHEN** a loan request has no associated facility report
- **THEN** the system SHALL identify that the required facility report is missing.

### Requirement: Loan request submission deadline
The system SHALL check whether each loan request was received at least 30 days before the exhibition opening.

#### Scenario: Request meets the submission deadline
- **WHEN** a loan request is received at least 30 days before the exhibition opening
- **THEN** the system SHALL identify the request as satisfying the submission deadline.

#### Scenario: Request misses the submission deadline
- **WHEN** a loan request is received fewer than 30 days before the exhibition opening
- **THEN** the system SHALL identify the request as not satisfying the submission deadline.

### Requirement: Loan request review
The system SHALL support the registrar's office in managing the review of loan requests.

The usual review duration is approximately 60 days. This duration is not a confirmed mandatory deadline.

#### Scenario: Request under review
- **WHEN** the registrar's office begins reviewing a loan request
- **THEN** the system SHALL allow the request to be tracked as undergoing review.

### Requirement: Loan approval and regional authorisation
The system SHALL require approval from the head of the registrar's office for every loan. For loans involving the movement of artworks outside the region, the required authorisation SHALL be checked by the head of the registrar's office.

#### Scenario: Loan awaiting approval
- **WHEN** a loan has not been approved by the head of the registrar's office
- **THEN** the system SHALL NOT consider the loan approved.

#### Scenario: Artwork leaving the region
- **WHEN** a proposed loan involves taking an artwork outside the region
- **THEN** the system SHALL support the head of the registrar's office in checking the required authorisation.

#### Scenario: Approval decision
- **WHEN** the head of the registrar's office approves a loan
- **THEN** the system SHALL record the approval decision.

### Requirement: Overlapping loan requests
The system SHALL support the registrar's office in identifying overlapping requests for the same artwork and assessing priority according to which exhibition is closer to the artwork's return date.

#### Scenario: Overlapping requests for the same artwork
- **WHEN** two loan requests concern the same artwork during overlapping periods
- **THEN** the system SHALL identify the conflict and provide the relevant exhibition and artwork return dates for the registrar's decision.
