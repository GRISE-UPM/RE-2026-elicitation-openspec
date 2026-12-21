# loan-document-preparation Specification

## Purpose

Defines the documentation and condition review required before an approved artwork loan proceeds to transportation.

## Requirements

### Requirement: Loan agreement preparation

The system SHALL allow registrar staff to prepare loan agreement records for approved artwork loans.

#### Scenario: Approved loan enters preparation

- **WHEN** registrar staff begin preparation for an approved loan
- **THEN** the system makes a loan agreement record available for preparation

#### Scenario: Unapproved loan enters preparation

- **WHEN** staff attempt to prepare an agreement for an unapproved loan
- **THEN** the system prevents preparation

### Requirement: Conservator condition review

The system SHALL require a conservator's review of the artwork's condition before the artwork is released for lending.

#### Scenario: Condition report is reviewed

- **WHEN** the conservator reviews the pre-departure condition report
- **THEN** the system records the review outcome

#### Scenario: Condition review is missing

- **WHEN** staff attempt to complete loan preparation without a recorded conservator review
- **THEN** the system identifies the missing review and prevents preparation completion

### Requirement: Condition report retention

The system SHALL retain the pre-departure artwork condition report with the associated loan record.

#### Scenario: Prepared loan documentation is viewed

- **WHEN** an authorized museum user opens the loan documentation
- **THEN** the system provides access to the associated pre-departure condition report

### Requirement: Loan agreement signatures

The system SHALL allow the required loan agreement signatures to be recorded for the head of the registrar's office acting on behalf of the museum and the borrowing institution acting on its own behalf.

#### Scenario: Both agreement signatures are recorded

- **WHEN** registrar staff record both required signatures for a loan agreement
- **THEN** the system identifies the agreement signature requirements as satisfied

#### Scenario: Required agreement signature is missing

- **WHEN** either required signature has not been recorded
- **THEN** the system identifies the outstanding signature and does not mark the agreement as fully signed
