# Spec Delta

## Purpose

The loan-condition-reports capability records artwork condition before and after an outgoing loan, enables conservator comparison and review, enforces timely borrower damage notification, and reminds responsible parties about incomplete paperwork and reports.

## ADDED Requirements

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
- **WHEN** an authorized museum user records the returned artwork's condition after the return date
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
The system SHALL require the borrowing institution to notify the museum of discovered artwork damage within 24 hours of discovery.

#### Scenario: Borrower reports damage on time
- **WHEN** an authorized borrower representative submits a damage notification no later than 24 hours after discovery
- **THEN** the system timestamps the notification, associates it with the loan and artwork, and records it as on time

#### Scenario: Borrower reports damage late
- **WHEN** an authorized borrower representative submits a damage notification more than 24 hours after discovery
- **THEN** the system records the notification and marks it as late

#### Scenario: Unauthorized damage notification
- **WHEN** a user without borrower authorization attempts to report loan damage
- **THEN** the system rejects the notification and leaves the loan damage record unchanged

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
