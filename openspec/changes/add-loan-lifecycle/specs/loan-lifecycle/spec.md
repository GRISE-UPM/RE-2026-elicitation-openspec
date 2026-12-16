# Spec Delta

## Purpose

Maintain loan lifecycle records, including dates, parties, artwork condition, status, extensions, and late-return charges.


## ADDED Requirements

### Requirement: Loan records contain lifecycle fields

The system SHALL maintain loan records containing the start date, return date, borrower, artwork barcode, condition report, and current status code.

#### Scenario: Recording a loan

- **WHEN** a loan is recorded in the system
- **THEN** the system SHALL maintain its start date, return date, borrower, artwork barcode, condition report, and status code.

#### Scenario: Loan status changes

- **WHEN** a loan progresses to a different lifecycle status
- **THEN** the system SHALL update its recorded status code.

### Requirement: Initial loan duration

The system SHALL limit the initial loan duration to a maximum of six months.

#### Scenario: Duration within the limit

- **WHEN** an initial loan duration is six months or less
- **THEN** the system SHALL consider the duration compliant with the initial duration limit.

#### Scenario: Duration exceeds the limit

- **WHEN** an initial loan duration exceeds six months
- **THEN** the system SHALL consider the duration non-compliant.

### Requirement: Committee-approved loan extension

The system SHALL allow a loan to be extended only once, for a maximum of three months, subject to committee approval.

#### Scenario: Valid extension approved

- **WHEN** a loan has not previously been extended
- **AND** the requested extension does not exceed three months
- **AND** the committee approves the extension
- **THEN** the system SHALL update the agreed return date and record the approved extension.

#### Scenario: Extension exceeds three months

- **WHEN** a requested extension exceeds three months
- **THEN** the system SHALL NOT approve the extension as compliant.

#### Scenario: Second extension requested

- **WHEN** a loan has already been extended once
- **THEN** the system SHALL NOT grant another extension.

#### Scenario: Extension without committee approval

- **WHEN** an extension request has not been approved by the committee
- **THEN** the system SHALL NOT extend the agreed return date.

### Requirement: Extension requests after the return date

The system SHALL allow extension requests to be submitted after the agreed return date.

#### Scenario: Extension requested after the return date

- **WHEN** an extension request is submitted after the agreed return date
- **THEN** the system SHALL allow the request to be recorded for committee consideration.

### Requirement: Late return fees

Late returns SHALL incur a fee of 100 euros per day. The system SHALL support calculating and recording the applicable late return fee.

#### Scenario: Artwork returned on time

- **WHEN** an artwork is returned on or before its applicable agreed return date
- **THEN** no late return fee SHALL be incurred.

#### Scenario: Artwork returned late

- **WHEN** an artwork is returned after its applicable agreed return date
- **AND** no retrospective extension affects the calculation
- **THEN** the system SHALL calculate the late return fee at 100 euros per late day.
