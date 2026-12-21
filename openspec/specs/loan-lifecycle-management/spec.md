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

### Requirement: Late artwork return fee

The system SHALL calculate a late-return fee of EUR 100 for each confirmed overdue day.

#### Scenario: Artwork is returned on time

- **WHEN** an artwork is returned without any overdue days
- **THEN** the system records a late-return fee of EUR 0

#### Scenario: Artwork is returned one day late

- **WHEN** an artwork is returned with one confirmed overdue day
- **THEN** the system calculates a late-return fee of EUR 100

#### Scenario: Artwork is returned multiple days late

- **WHEN** an artwork is returned with five confirmed overdue days
- **THEN** the system calculates a late-return fee of EUR 500

### Requirement: Borrower handling fee responsibility

The system SHALL record the borrowing institution as responsible for paying the museum's handling fee.

#### Scenario: Handling fee is associated with a loan

- **WHEN** registrar staff record a handling fee for an artwork loan
- **THEN** the system identifies the borrowing institution as responsible for paying that fee

### Requirement: Lost artwork replacement

The system SHALL identify an equivalent replacement artwork as a borrower obligation when a borrowed artwork is lost.

#### Scenario: Borrowed artwork is recorded as lost

- **WHEN** registrar staff record that a borrowed artwork has been lost
- **THEN** the system records the borrower's obligation to provide an equivalent replacement artwork

### Requirement: Restoration provider selection

The system SHALL allow registrar staff to record the restoration provider selected by the borrower for damaged artwork.

#### Scenario: Borrower selects a restoration provider

- **WHEN** registrar staff register the restoration provider selected by the borrower
- **THEN** the system associates the selected provider with the corresponding artwork damage incident

### Requirement: Insured restoration cost responsibility

The system SHALL record the borrower's insurer as responsible for restoration costs covered by the borrower's insurance.

#### Scenario: Restoration is covered by insurance

- **WHEN** registrar staff record restoration costs covered by the borrower's insurance
- **THEN** the system associates the insured restoration costs with the borrower's insurer
