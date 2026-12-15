# loan-approval Specification

## Purpose

Make sure that every loan has the approvals that the museum requires, according to the value of the work, before the loan goes ahead.

## Requirements

### Requirement: Approval by the head of the registrar's office

The system SHALL require the approval of the head of the registrar's office for every loan.

#### Scenario: Work worth 100,000 euros or less

- **GIVEN** a requested work worth 100,000 euros or less
- **WHEN** the head of the registrar's office approves the loan
- **THEN** the loan is approved

#### Scenario: Approval refused

- **WHEN** the head of the registrar's office refuses the loan
- **THEN** the loan is not approved

### Requirement: Additional approvals for valuable works

For works worth more than 100,000 euros, the system SHALL also require the approval of the director and the approval of the committee.

#### Scenario: All approvals given

- **GIVEN** a requested work worth more than 100,000 euros
- **WHEN** the head of the registrar's office, the director and the committee have approved the loan
- **THEN** the loan is approved

#### Scenario: An approval is missing

- **GIVEN** a requested work worth more than 100,000 euros
- **WHEN** at least one of the three approvals has not been given
- **THEN** the loan is not approved
- **AND** the system shows which approvals are pending

### Requirement: Committee members

The committee SHALL be made up of the director, three people from the registrar's office and four curators, and the system SHALL accept votes only from them.

#### Scenario: Member votes

- **WHEN** a member of the committee votes
- **THEN** the system records the vote

#### Scenario: Other person votes

- **WHEN** a person who is not a member of the committee tries to vote
- **THEN** the system refuses the vote

### Requirement: Committee decision

The system SHALL determine the decision of the committee by majority, and the director SHALL decide when there is a tie.

#### Scenario: Majority in favour

- **WHEN** the voting ends with more votes in favour than against
- **THEN** the committee's decision is to approve

#### Scenario: Majority against

- **WHEN** the voting ends with more votes against than in favour
- **THEN** the committee's decision is to refuse

#### Scenario: Tie

- **WHEN** the voting ends with the same number of votes in favour and against
- **THEN** the system asks the director to decide
- **AND** the director's choice becomes the committee's decision
