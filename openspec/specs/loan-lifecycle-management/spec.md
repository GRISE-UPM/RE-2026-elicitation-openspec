# loan-lifecycle-management Specification

## Purpose

Supports loan extensions, damage reports, return assessment, display rest periods, and loan closure.

## Requirements

### Requirement: Loan extension approval

The system SHALL allow a loan to be extended only once, for no more than three months, and only with committee approval.

#### Scenario: Extension is approved

- **WHEN** an extension of three months or less receives committee approval for a loan with no previous approved extension
- **THEN** the system records the approved extension and updates the loan end date

#### Scenario: Second extension is requested

- **WHEN** staff attempt to approve another extension for a loan that has already been extended
- **THEN** the system prevents the additional extension

#### Scenario: Extension exceeds duration limit

- **WHEN** an extension exceeds three months
- **THEN** the system prevents approval of that extension and identifies the duration limit

#### Scenario: Committee approval is missing

- **WHEN** an extension has not received committee approval
- **THEN** the system does not update the loan end date

### Requirement: Extension request recording

The system SHALL allow registrar staff to record loan extension requests and their submission dates.

#### Scenario: Extension request is recorded

- **WHEN** registrar staff register an extension request
- **THEN** the system associates the request and its submission date with the relevant loan

### Requirement: Borrower damage report

The system SHALL allow registrar staff to record damage reports received from borrowers, who must notify the museum of artwork damage within 24 hours.

#### Scenario: Damage report is received

- **WHEN** registrar staff register a damage report received from a borrower
- **THEN** the system associates the report and its receipt time with the relevant artwork and loan

### Requirement: Return condition comparison

The system SHALL allow the conservator to record a comparison between the returned artwork's condition and its pre-departure condition report.

#### Scenario: Returned condition matches

- **WHEN** the conservator records that the artwork's condition matches the pre-departure report
- **THEN** the system retains the assessment result

#### Scenario: Returned condition differs

- **WHEN** the conservator identifies differences from the pre-departure report
- **THEN** the system retains the identified differences for follow-up

### Requirement: Returned artwork rest period

The system SHALL identify returned artwork as unavailable for display until 48 hours have elapsed from its recorded return time.

#### Scenario: Rest period has not ended

- **WHEN** fewer than 48 hours have elapsed since the recorded return
- **THEN** the system indicates that the artwork is unavailable for display

#### Scenario: Rest period has ended

- **WHEN** at least 48 hours have elapsed since the recorded return
- **THEN** the system indicates that the required rest period is complete

### Requirement: Loan closure

The system SHALL allow authorized registrar staff to record loan closure.

#### Scenario: Registrar closes a loan

- **WHEN** authorized registrar staff record loan closure
- **THEN** the system retains the closure status, date, and responsible staff member
