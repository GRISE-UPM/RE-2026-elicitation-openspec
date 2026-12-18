# loan-lifecycle Specification

## Purpose

Tracks each artwork loan from request through return, preserving its lifecycle and the actions users take. It also governs the single committee-approved extension that may be granted for a loan.

## Requirements

### Requirement: Loan progress is tracked from request through return
The system SHALL track each loan's current lifecycle status from request through return, including its approval or rejection, shipment, and receipt.

#### Scenario: Loan request enters lifecycle tracking
- **WHEN** a loan request is submitted
- **THEN** the system tracks the loan with a request-submitted status

#### Scenario: Loan progresses through shipment and return
- **WHEN** a user records shipment, receipt, or return of the artwork
- **THEN** the system updates the loan's current status to reflect the latest recorded lifecycle event

### Requirement: User actions on a loan are preserved in its history
The system SHALL preserve a complete history of actions performed by users on each loan, identifying who performed each action and when.

#### Scenario: User performs a loan action
- **WHEN** a user approves or rejects a loan, ships or receives the artwork, or updates a condition report
- **THEN** the system records the user's identity, the action, and when it occurred in that loan's history

#### Scenario: Loan history is retrieved
- **WHEN** a user requests a loan's action history
- **THEN** the system presents the recorded actions in chronological order without losing earlier entries

### Requirement: A loan may receive one committee-approved extension
The system SHALL allow a loan that has not been extended and whose artwork has not been returned to receive one committee-approved extension of no more than three months.

#### Scenario: Committee approves an eligible extension
- **GIVEN** the artwork has not been returned and the loan has not previously been extended
- **WHEN** the committee approves an extension of up to three months
- **THEN** the system records the approval, updates the scheduled return date, and marks the loan as extended

#### Scenario: Extension is requested after the scheduled return date
- **GIVEN** the scheduled return date has passed but the artwork has not been returned
- **WHEN** an extension request is submitted
- **THEN** the system accepts the request for committee review

#### Scenario: Extension is not eligible
- **GIVEN** the loan has already been extended or the artwork has been returned
- **WHEN** another extension is requested
- **THEN** the system does not grant another extension

#### Scenario: Requested extension exceeds three months
- **GIVEN** the artwork has not been returned and the loan has not previously been extended
- **WHEN** an extension longer than three months is requested
- **THEN** the system does not grant the requested extension

### Requirement: Artwork loans have a maximum duration
The system SHALL set a maximum duration of six months for an artwork loan. This limit is stated separately from the existing extension allowance; whether an extension may result in a total loan period longer than six months remains unresolved.

#### Scenario: Loan duration exceeds six months
- **WHEN** a duration longer than six months is assigned to an artwork loan
- **THEN** the system rejects that duration
