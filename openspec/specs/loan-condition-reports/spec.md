# loan-condition-reports Specification

## Purpose

The loan-condition-reports capability records artwork condition before and after an outgoing loan, enables conservator comparison and review, enforces timely borrower damage notification, and reminds responsible parties about incomplete paperwork and reports.

## Requirements

### Requirement: Pre-loan condition report
The system SHALL require an authorized user to create a condition report before an approved artwork loan is dispatched.

#### Scenario: Complete pre-loan report is recorded
- **WHEN** an authorized museum user creates a complete condition report for an approved loan before dispatch
- **THEN** the system associates the report, its recorded date, attachments, and reviewer identity with the loan

#### Scenario: Loan is dispatched without a report
- **WHEN** authorized staff attempt to dispatch an approved loan without a complete pre-loan condition report
- **THEN** the system blocks dispatch and identifies the missing report

### Requirement: Post-return condition report
The system SHALL require an authorized user to create a post-return condition report after the artwork is returned.

#### Scenario: Post-return report is recorded
- **WHEN** an authorized museum user records the returned artwork's condition after the artwork is returned
- **THEN** the system associates the post-return report, recorded date, attachments, and reviewer identity with the loan

#### Scenario: Loan history is closed before report completion
- **WHEN** staff attempt to close a returned loan without a complete post-return condition report
- **THEN** the system prevents closure and identifies the missing report

### Requirement: Conservator condition comparison
The system SHALL allow the conservator to compare the pre-loan and post-return condition reports and record a comparison outcome.

#### Scenario: Conservator finds a condition change
- **WHEN** the conservator compares both reports and identifies a change
- **THEN** the system records the comparison, change description, conservator identity, and review date

#### Scenario: Conservator confirms no change
- **WHEN** the conservator compares both reports and finds no condition change
- **THEN** the system records a no-change outcome with the conservator identity and review date

### Requirement: Twenty-four-hour borrower damage notification
The system SHALL enforce the policy requiring the borrowing institution to notify the museum of discovered artwork damage within 24 hours of discovery and SHALL record received damage reports against the loan.

#### Scenario: Museum staff record a borrower damage notification
- **WHEN** authorized museum staff record a damage notification reported by the borrowing institution along with the discovery and notification times
- **THEN** the system timestamps the record and associates the damage report with the outgoing loan and artwork

#### Scenario: Unauthorized user attempts to record damage
- **WHEN** an unauthorized user attempts to record a loan damage notification
- **THEN** the system rejects the action and leaves the loan damage record unchanged

### Requirement: Automatic pending-item reminders
The system SHALL automatically create and schedule reminders for incomplete loan paperwork or condition reports until they are complete or cancelled.

#### Scenario: Pending paperwork exists
- **WHEN** required loan paperwork remains incomplete after its configured reminder date
- **THEN** the system creates a reminder for the responsible party and records the reminder date

#### Scenario: Pending condition report exists
- **WHEN** a required pre-loan or post-return condition report remains incomplete after its configured reminder date
- **THEN** the system creates a reminder for the responsible party and records the report and reminder dates

#### Scenario: Pending item becomes complete
- **WHEN** required paperwork or a condition report is completed or cancelled
- **THEN** the system stops creating new reminders for that pending item and preserves reminder history

### Requirement: Borrower arrival condition report
The system SHALL allow an authorized borrower to create a condition report with photographs when the artwork arrives at the borrowing institution.

#### Scenario: Borrower records an arrival report
- **WHEN** an authorized borrower creates a complete condition report with photographs after the artwork arrives
- **THEN** the system associates the report, photographs, arrival date, borrower identity, and reviewer identity with the loan

#### Scenario: Unauthorized user records an arrival report
- **WHEN** a user who is not the authorized borrower attempts to create an arrival condition report
- **THEN** the system rejects the report and leaves the loan condition record unchanged

#### Scenario: Arrival report is recorded before arrival
- **WHEN** an authorized borrower attempts to create an arrival condition report before the artwork has arrived
- **THEN** the system rejects the report and requires a recorded arrival

### Requirement: Borrower insurer restoration responsibility
The system SHALL record that the borrower's insurer pays for restoration of damage discovered during the loan while preserving the 24-hour damage notification rule.

#### Scenario: Borrower identifies the insurer
- **WHEN** an authorized borrower records the insurer responsible for damage restoration
- **THEN** the system associates the insurer identity and restoration responsibility with the loan

#### Scenario: Damage notification remains timely
- **WHEN** the borrowing institution reports discovered damage within 24 hours of discovery
- **THEN** the system records the damage report and preserves the 24-hour notification outcome

#### Scenario: Damage notification exceeds 24 hours
- **WHEN** the borrowing institution reports discovered damage more than 24 hours after discovery
- **THEN** the system records the late notification and identifies that the 24-hour policy was missed

### Requirement: Automatic return reminders
The system SHALL automatically create and schedule return reminders for outstanding loan returns until the return is complete or cancelled.

#### Scenario: Return remains outstanding
- **WHEN** an outstanding loan return reaches its configured reminder date
- **THEN** the system creates a return reminder for the responsible party and records the reminder date

#### Scenario: Return is completed
- **WHEN** an outstanding loan return is recorded as complete
- **THEN** the system stops creating new return reminders and preserves reminder history

#### Scenario: Return is cancelled
- **WHEN** an outstanding loan return is cancelled
- **THEN** the system stops creating new return reminders and preserves reminder history
