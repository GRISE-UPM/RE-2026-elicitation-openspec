# Spec Delta

## MODIFIED Requirements

### Requirement: Loan agreement preparation
The system SHALL allow registrar staff to prepare loan agreement records for approved artwork loans.

#### Scenario: Approved loan enters preparation
- **WHEN** registrar staff begin preparation for an approved loan
- **THEN** the system makes a loan agreement record available for preparation

#### Scenario: Unapproved loan enters preparation
- **WHEN** staff attempt to prepare an agreement for an unapproved loan
- **THEN** the system prevents preparation

#### Scenario: Loan agreement is signed
- **WHEN** the loan agreement is prepared for an approved loan
- **THEN** the system requires a signature from the head of the registrar's office on behalf of the museum and a signature from the borrowing institution on its own behalf

#### Scenario: Required agreement signature is missing
- **WHEN** preparation is completed without either required museum or borrower signature
- **THEN** the system identifies the missing signature and prevents agreement completion
