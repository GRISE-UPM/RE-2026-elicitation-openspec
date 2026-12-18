# loan-extensions Specification

## Purpose

Lets a borrower keep a lent work longer, once per loan, for at most three months and never beyond six months in total, when the committee approves it; requests can arrive at any time, and those with less than thirty days' notice are marked as late notice for the committee.

## Requirements

### Requirement: Request an extension
The system SHALL allow a registrar's office user to register an extension request for an approved loan, stating the new return date.

#### Scenario: Valid request
- **WHEN** a user registers an extension request thirty days or more before the return date for a loan with no previous extension, asking up to three months more
- **THEN** the system registers the request as pending the committee's decision

### Requirement: Notice period for an extension
The system SHALL accept an extension request at any time, including after the loan's return date, and SHALL mark a request received fewer than thirty days before the return date as "late notice" so that the committee sees it when it decides.

#### Scenario: Request too late
- **WHEN** an extension request is received ten days before the return date
- **THEN** the system registers it as pending the committee's decision
- **AND** marks it as late notice

#### Scenario: Request on time
- **WHEN** an extension request is received thirty days or more before the return date
- **THEN** the system registers it as pending the committee's decision
- **AND** does not mark it as late notice

#### Scenario: Request after the return date
- **WHEN** an extension request is received five days after the return date
- **THEN** the system registers it as pending the committee's decision
- **AND** marks it as late notice

### Requirement: One extension per loan
The system SHALL allow at most one extension for each loan.

#### Scenario: Second extension
- **WHEN** a user registers an extension request for a loan that has already been extended
- **THEN** the system rejects the request
- **AND** records "loan already extended" as the reason

### Requirement: Maximum length of an extension
The system SHALL reject an extension that moves the return date more than three months after the original return date, or that makes the whole loan last more than six months.

#### Scenario: Three months
- **WHEN** a request asks for a return date exactly three months after the original one, and the whole loan stays within six months
- **THEN** the system accepts the request for the committee's decision

#### Scenario: More than three months
- **WHEN** a request asks for a return date four months after the original one
- **THEN** the system rejects the request
- **AND** records "extension too long" as the reason

#### Scenario: Total over six months
- **WHEN** a request asks for two more months for a loan that already lasts five months
- **THEN** the system rejects the request
- **AND** records "loan period over six months" as the reason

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
