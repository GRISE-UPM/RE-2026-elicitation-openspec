# Spec Delta

## Purpose

Maintain loan lifecycle records, including dates, parties, artwork condition, status, extensions, and late-return charges.

## ADDED Requirements

### Requirement: Loan records contain lifecycle fields
The system SHALL maintain loan records containing the start date, return date, borrower, artwork barcode, condition report, and status code that changes as the loan progresses.

#### Scenario: Loan record is maintained
- **WHEN** a loan record is created or updated
- **THEN** the record includes the start date, return date, borrower, artwork barcode, condition report, and status code

#### Scenario: Loan progress changes status
- **WHEN** the loan progresses through a lifecycle activity
- **THEN** the loan status code changes

### Requirement: Initial loans last at most six months
The system SHALL ensure the initial loan duration is at most six months.

#### Scenario: Initial duration is within the limit
- **WHEN** an initial loan is set to a duration of six months or less
- **THEN** the system accepts the initial duration

#### Scenario: Initial duration exceeds the limit
- **WHEN** an initial loan is set to a duration greater than six months
- **THEN** the system does not accept the initial duration

### Requirement: A loan may receive one committee-approved extension
The system SHALL allow a loan to be extended once for up to three months after committee approval.

#### Scenario: Extension is approved
- **WHEN** one extension request is approved by the committee
- **THEN** the loan return date may be extended by up to three months

#### Scenario: Extension limit is exceeded
- **WHEN** a requested extension exceeds three months
- **THEN** the system does not accept the extension

### Requirement: Extension requests may be submitted after the return date
The system SHALL allow an extension request to be submitted after the loan's return date.

#### Scenario: Request submitted after return date
- **WHEN** an extension request is submitted after the recorded return date
- **THEN** the system accepts the request for committee consideration

### Requirement: Late returns are charged per day
The system SHALL charge 100 euros for each day a loan is returned late.

#### Scenario: Loan is returned late
- **WHEN** a loan is returned after its return date
- **THEN** the system charges 100 euros per late day

#### Scenario: Retroactive extension fee treatment is unresolved
- **WHEN** an extension request submitted after the return date is later approved
- **THEN** the system leaves retrospective late-fee treatment unresolved

### Requirement: Combined duration ambiguity remains unresolved
The maximum total duration after combining an initial loan and an extension SHALL remain unresolved.

#### Scenario: Combined duration is evaluated
- **WHEN** an initial loan of up to six months is combined with an extension of up to three months
- **THEN** the system does not invent a maximum combined duration
