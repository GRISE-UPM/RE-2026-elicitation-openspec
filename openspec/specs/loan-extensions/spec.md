# loan-extensions Specification

## Purpose

Lets a borrower ask once to keep borrowed artworks longer, within set limits, subject to the committee's approval.

## Requirements

### Requirement: Request an extension
The system SHALL let registrar's office staff record a borrower's request to extend an approved loan to a new return date, whether or not the loan's works have left. The system SHALL record an accepted request as pending the committee's decision.

#### Scenario: Borrower asks for a two-month extension in time
- **GIVEN** an approved loan whose return date is in 60 days
- **WHEN** staff record the borrower's request to extend it by two months
- **THEN** the system records the extension request as pending the committee's decision

#### Scenario: Borrower asks while the works are away
- **GIVEN** an approved loan whose works have left the museum and whose return date is in 60 days
- **WHEN** staff record the borrower's request to extend it by one month
- **THEN** the system records the extension request as pending the committee's decision

### Requirement: One extension request per loan
The system SHALL accept only one extension request per loan. It SHALL refuse any further request for the same loan and say why.

#### Scenario: Second request for the same loan
- **GIVEN** a loan that already has an extension request
- **WHEN** staff record a second request to extend it
- **THEN** the system refuses the request
- **AND** says that a loan can be extended only once

### Requirement: Three months at most
The system SHALL refuse an extension request whose new return date is more than three months after the current return date, and say why.

#### Scenario: Extension of exactly three months
- **GIVEN** an approved loan whose return date is 1 June, in 60 days
- **WHEN** staff record the borrower's request for a new return date of 1 September
- **THEN** the system records the extension request as pending the committee's decision

#### Scenario: Extension of more than three months
- **GIVEN** an approved loan whose return date is 1 June, in 60 days
- **WHEN** staff record the borrower's request for a new return date of 2 September
- **THEN** the system refuses the request
- **AND** says that an extension can be at most three months

### Requirement: Thirty days' notice before the return date
The system SHALL accept an extension request only if it arrives at least thirty days before the current return date. It SHALL refuse a later request and say why.

#### Scenario: Request arrives thirty days before the return date
- **GIVEN** an approved loan whose return date is 30 days after the request arrived
- **WHEN** staff record the borrower's request for a one-month extension
- **THEN** the system records the extension request as pending the committee's decision

#### Scenario: Request arrives twenty-nine days before the return date
- **GIVEN** an approved loan whose return date is 29 days after the request arrived
- **WHEN** staff record the borrower's request for a one-month extension
- **THEN** the system refuses the request
- **AND** says that extensions must be requested at least thirty days before the return date

### Requirement: The committee decides every extension
The system SHALL let only users marked as committee members approve or reject an extension request pending a decision. Approval SHALL change the loan's return date to the requested one. Rejection SHALL leave it unchanged.

#### Scenario: Committee approves an extension
- **GIVEN** an extension request pending a decision, asking to move the return date from 1 June to 1 August
- **WHEN** the committee approves it
- **THEN** the loan's return date becomes 1 August

#### Scenario: Committee rejects an extension
- **GIVEN** an extension request pending a decision, asking to move the return date from 1 June to 1 August
- **WHEN** the committee rejects it
- **THEN** the loan's return date stays 1 June

#### Scenario: Someone outside the committee tries to decide
- **GIVEN** an extension request pending a decision
- **WHEN** a user who is not a committee member tries to approve or reject it
- **THEN** the system refuses the action
- **AND** the request stays pending a decision
