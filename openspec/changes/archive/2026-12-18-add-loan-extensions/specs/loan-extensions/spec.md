## ADDED Requirements

### Requirement: Request an extension
The system SHALL allow a registrar's office user to register an extension request for an approved loan, stating the new return date.

#### Scenario: Valid request
- **WHEN** a user registers an extension request thirty days or more before the return date for a loan with no previous extension, asking up to three months more
- **THEN** the system registers the request as pending the committee's decision

### Requirement: Notice period for an extension
The system SHALL reject an extension request received fewer than thirty days before the loan's return date.

#### Scenario: Request too late
- **WHEN** an extension request is received ten days before the return date
- **THEN** the system rejects the request
- **AND** records "insufficient notice" as the reason

### Requirement: One extension per loan
The system SHALL allow at most one extension for each loan.

#### Scenario: Second extension
- **WHEN** a user registers an extension request for a loan that has already been extended
- **THEN** the system rejects the request
- **AND** records "loan already extended" as the reason

### Requirement: Maximum length of an extension
The system SHALL reject an extension that moves the return date more than three months after the original return date.

#### Scenario: Three months
- **WHEN** a request asks for a return date exactly three months after the original one
- **THEN** the system accepts the request for the committee's decision

#### Scenario: More than three months
- **WHEN** a request asks for a return date four months after the original one
- **THEN** the system rejects the request
- **AND** records "extension too long" as the reason

### Requirement: Committee decision
The system SHALL require the committee's approval for an extension and SHALL record its decision and the date.

#### Scenario: Committee approves
- **WHEN** a user records the committee's approval of a pending extension
- **THEN** the system sets the new return date in the loan
- **AND** adds the extension to the history of the loan

#### Scenario: Committee rejects
- **WHEN** a user records the committee's rejection of a pending extension
- **THEN** the system keeps the original return date
- **AND** records the decision date
