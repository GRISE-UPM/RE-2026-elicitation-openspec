# Spec Delta

## ADDED Requirements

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
