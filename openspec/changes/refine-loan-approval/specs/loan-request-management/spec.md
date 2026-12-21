# Spec Delta

## MODIFIED Requirements

### Requirement: Loan request registration
The system SHALL allow registrar staff to register artwork loan requests received by email.

#### Scenario: Loan request is registered
- **WHEN** registrar staff register a request at least 30 days before the exhibition opening
- **THEN** the system stores the request for review

#### Scenario: Request is submitted too late
- **WHEN** registrar staff register a request fewer than 30 days before the exhibition opening
- **THEN** the system identifies the request as outside the required notice period

#### Scenario: Request information is incomplete
- **WHEN** registrar staff attempt to complete registration without the required request information
- **THEN** the system identifies the missing information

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

## ADDED Requirements

### Requirement: Maximum loan period
The system SHALL enforce a maximum loan period of six months while preserving whether extensions are included as an unresolved policy question.

#### Scenario: Loan period is six months or less
- **WHEN** a loan period, excluding any unresolved extension treatment, is six months or less
- **THEN** the system allows the period to proceed to approval

#### Scenario: Loan period exceeds six months
- **WHEN** a loan period exceeds six months
- **THEN** the system prevents approval and identifies the maximum-period rule

#### Scenario: Maximum period and extensions conflict
- **WHEN** staff evaluate whether an approved loan or extension remains within the six-month maximum
- **THEN** the system preserves the extension-inclusion question for resolution without inventing a rule

### Requirement: Curator loan approval and condition responsibility
Curators SHALL provide approval for loan requests and SHALL be responsible for the artwork's condition during the loan.

#### Scenario: Curator provides approval
- **WHEN** a curator records approval for a loan
- **THEN** the system retains the curator approval and condition responsibility

#### Scenario: Curator records condition responsibility
- **WHEN** an active loan is associated with a curator
- **THEN** the system retains that curator's responsibility for the artwork's condition during the loan

### Requirement: High-value artwork director approval
An artwork valued above EUR 100,000 SHALL require director approval in addition to committee approval, while the exact approval stage remains unresolved.

#### Scenario: High-value artwork reaches approval
- **WHEN** a loan for artwork valued above EUR 100,000 has committee approval but no recorded director approval
- **THEN** the system identifies the outstanding director approval and does not mark final approval complete

#### Scenario: High-value artwork has director approval
- **WHEN** an artwork valued above EUR 100,000 has both committee and director approval
- **THEN** the system retains both approvals and leaves the exact prior or subsequent stage documented as unresolved
