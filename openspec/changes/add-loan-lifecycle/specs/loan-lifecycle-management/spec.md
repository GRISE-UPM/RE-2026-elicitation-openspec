# Spec Delta

## Purpose

Manages controlled loan extensions, borrower damage reports, return assessment, display rest periods, and final closure.

## ADDED Requirements

### Requirement: Loan extension approval
The system SHALL allow a loan to be extended only once, for no more than three months, and only with committee approval.

#### Scenario: Eligible extension is approved
- **WHEN** an active loan with no prior extension receives committee approval for a period of three months or less
- **THEN** the system records the approved extension and updates the loan end date

#### Scenario: Second extension is requested
- **WHEN** a loan that has already been extended receives another extension request
- **THEN** the system rejects the request because a loan may be extended only once

#### Scenario: Extension exceeds duration limit
- **WHEN** an extension request would extend the loan for more than three months
- **THEN** the system rejects the request and identifies the duration limit

#### Scenario: Committee approval is missing
- **WHEN** an extension request is submitted without committee approval
- **THEN** the system does not extend the loan

### Requirement: Extension request deadline conflict
The system SHALL preserve both the 30-day notice requirement and the possibility of requests after the return date as unresolved policy information.

#### Scenario: Request is submitted at least 30 days before return
- **WHEN** a borrower submits an extension request at least 30 days before the scheduled return date
- **THEN** the system records the request in the resolved notice-period case

#### Scenario: Request deadline information conflicts
- **WHEN** a request is submitted contrary to the 30-day notice requirement or after the scheduled return date
- **THEN** the system records the request and marks the deadline conflict for resolution without deciding a new rule

### Requirement: Borrower damage report
The system SHALL require borrowers to report artwork damage within 24 hours of discovering it.

#### Scenario: Damage is reported on time
- **WHEN** a borrower records a damage report within 24 hours of discovery
- **THEN** the system retains the report and associates it with the active loan

#### Scenario: Damage is reported after 24 hours
- **WHEN** a damage report is submitted more than 24 hours after the recorded discovery time
- **THEN** the system records the late report and flags it for registrar follow-up

### Requirement: Return condition comparison
The system SHALL require the conservator to compare an artwork's returned condition with its pre-departure condition report.

#### Scenario: Returned condition matches
- **WHEN** the conservator compares a returned artwork with the pre-departure report and records no condition change
- **THEN** the system retains the comparison and marks the return assessment complete

#### Scenario: Returned condition differs
- **WHEN** the conservator identifies a condition change during comparison
- **THEN** the system retains the differences and marks the return for follow-up

### Requirement: Returned artwork rest period
The system SHALL prevent a returned artwork from being displayed again until 48 hours have elapsed from its return.

#### Scenario: Artwork is displayed after rest
- **WHEN** an authorized user requests display of a returned artwork after 48 hours
- **THEN** the system permits the display request

#### Scenario: Artwork is displayed before rest period ends
- **WHEN** an authorized user requests display of a returned artwork before 48 hours have elapsed
- **THEN** the system rejects the display request and reports the remaining rest period

### Requirement: Loan closure
The system SHALL allow registrar staff to manage final loan closure after required return processing is complete.

#### Scenario: Registrar closes completed loan
- **WHEN** registrar staff close a loan with a completed return and conservator assessment
- **THEN** the system marks the loan closed and records the closing registrar

#### Scenario: Registrar attempts premature closure
- **WHEN** registrar staff attempt to close a loan before return and conservator assessment are complete
- **THEN** the system rejects closure and identifies the incomplete lifecycle work
