# Spec Delta

## ADDED Requirements

### Requirement: Initial loan duration
The system SHALL limit the initial duration of an approved outgoing artwork loan to no more than 3 calendar months from the agreed loan start date.

#### Scenario: Initial duration is 3 months or less
- **WHEN** an approved loan is scheduled for an initial period of 3 calendar months or less
- **THEN** the system sets the agreed initial return date to the corresponding calendar date 3 months or less after the loan start

#### Scenario: Initial duration exceeds 3 months
- **WHEN** staff attempt to approve or register an initial loan period longer than 3 calendar months
- **THEN** the system rejects the loan period and requires an initial duration of no more than 3 calendar months

### Requirement: Loan insurance and transport requirements
The system SHALL require wall-to-wall insurance coverage for the loan period and SHALL record that transport is arranged and paid for by the borrowing institution.

#### Scenario: Required obligations are recorded
- **WHEN** authorized staff activate an approved loan with wall-to-wall insurance and borrower-arranged transport recorded
- **THEN** the system activates the loan and retains both obligation records

#### Scenario: Insurance coverage is missing
- **WHEN** authorized staff attempt to activate an approved loan without wall-to-wall insurance coverage
- **THEN** the system rejects activation until wall-to-wall insurance is recorded

#### Scenario: Transport responsibility is missing
- **WHEN** authorized staff attempt to activate an approved loan without borrower-arranged transport recorded
- **THEN** the system rejects activation until the borrowing institution's transport responsibility is recorded

### Requirement: Committee-approved loan extension
The system SHALL allow exactly one committee-approved extension of up to 3 calendar months for an approved loan, including when the request or decision occurs after the original return date.

#### Scenario: Committee approves a pre-return extension
- **WHEN** the committee approves a 3-calendar-month-or-less extension before the original return date and the loan has no previous extension
- **THEN** the system updates the agreed return date and records the committee decision

#### Scenario: Committee approves an overdue extension
- **WHEN** the committee approves an extension after the original return date and the loan has no previous extension
- **THEN** the system updates the agreed return date, records the committee decision and approval date, and ends new late-fee accrual prospectively as specified by the return date rules

#### Scenario: A second extension is requested
- **WHEN** the committee or staff attempt to grant a second extension to the same loan
- **THEN** the system rejects the extension and leaves the existing agreed return date unchanged

#### Scenario: Extension exceeds 3 months
- **WHEN** a committee or staff member attempts to approve an extension longer than 3 calendar months
- **THEN** the system rejects the extension and does not change the agreed return date

### Requirement: Late return fee
The system SHALL charge EUR 100 for every calendar day an approved loan remains unreturned after the agreed return date.

#### Scenario: Loan remains overdue
- **WHEN** an approved loan has not been recorded as returned and the current museum calendar date is after the agreed return date
- **THEN** the system calculates EUR 100 for each elapsed calendar day after the agreed return date

#### Scenario: Loan is returned on time
- **WHEN** an approved loan is recorded as returned on or before the agreed return date
- **THEN** the system calculates no late return fee

#### Scenario: Loan is returned after its due date
- **WHEN** an approved loan is recorded as returned after the agreed return date
- **THEN** the system preserves the daily late fee calculated through the actual return date

### Requirement: Loan return and history
The system SHALL retain a historical record of every approved or historical outgoing loan, including dates, insurance, transport responsibility, extension decisions, actual return, and late fees.

#### Scenario: Staff records a return
- **WHEN** authorized museum staff record the actual return date for an approved loan
- **THEN** the system marks the loan returned and preserves the actual return date and final fee information in history

#### Scenario: Staff reviews historical loans
- **WHEN** authorized museum staff view a completed or overdue loan
- **THEN** the system displays the original duration, agreed return date, insurance coverage, transport responsibility, extensions, actual return date, and late fee history
