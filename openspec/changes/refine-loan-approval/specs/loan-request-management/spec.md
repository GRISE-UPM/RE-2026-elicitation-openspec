# Spec Delta

## MODIFIED Requirements

### Requirement: Loan request registration

The system SHALL allow registrar staff to register artwork loan requests received by email, including the actual request receipt date and planned exhibition opening date.

#### Scenario: Loan request is registered

- **WHEN** registrar staff register a request with the borrowing institution, requested artwork, proposed loan period, receipt date, and exhibition opening date
- **THEN** the system stores the request for review

#### Scenario: Request information is incomplete

- **WHEN** registrar staff attempt to complete registration without the required request information
- **THEN** the system identifies the missing information

## ADDED Requirements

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
