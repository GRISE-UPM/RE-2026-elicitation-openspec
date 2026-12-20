# Spec Delta

## MODIFIED Requirements

### Requirement: Initial loan duration
The system SHALL limit the initial duration of an approved incoming or outgoing artwork loan to no more than 3 calendar months from the agreed loan start date, and SHALL limit the total loan duration (including any extension) to no more than 6 calendar months.

#### Scenario: Initial duration is 3 months or less
- **WHEN** an approved loan is scheduled for an initial period of 3 calendar months or less
- **THEN** the system sets the agreed initial return date to the corresponding calendar date 3 months or less after the loan start

#### Scenario: Initial duration exceeds 3 months
- **WHEN** staff attempt to approve or register an initial loan period longer than 3 calendar months
- **THEN** the system rejects the loan period and requires an initial duration of no more than 3 calendar months

#### Scenario: Extension would exceed 6 months total
- **WHEN** authorized staff attempt to extend a loan beyond a total duration of 6 calendar months from the original loan start date
- **THEN** the system rejects the extension and requires a return date no later than 6 calendar months after the original loan start

### Requirement: Loan insurance and transport requirements
The system SHALL require the museum to cover insurance and transport for an approved incoming or outgoing loan, SHALL charge the borrowing institution only the handling fee, and SHALL record the applicable insurance, carrier, and courier evidence.

#### Scenario: Required obligations are recorded
- **WHEN** authorized staff activate an approved loan with museum-covered insurance and transport, the borrower handling fee, and all required evidence recorded
- **THEN** the system activates the loan and retains the obligation and evidence records

#### Scenario: Insurance coverage is missing
- **WHEN** authorized staff attempt to activate an approved loan that requires insurance without museum-covered insurance recorded
- **THEN** the system rejects activation until museum-covered insurance is recorded

#### Scenario: Transport responsibility is missing
- **WHEN** authorized staff attempt to activate an approved loan without museum-covered transport recorded
- **THEN** the system rejects activation until museum-covered transport is recorded

#### Scenario: An unapproved carrier is selected
- **WHEN** staff select a carrier that is not on the museum's approved fine-art carrier list
- **THEN** the system rejects the carrier selection and requires an approved fine-art carrier

#### Scenario: A high-value work lacks a museum courier
- **WHEN** staff attempt to activate a loan for a work worth more than EUR 100,000 without a museum courier assigned
- **THEN** the system rejects activation until a museum courier is assigned

#### Scenario: A high-value work has a museum courier
- **WHEN** staff activate a loan for a work worth more than EUR 100,000 with a museum courier assigned
- **THEN** the system accepts the activation and retains the courier assignment

#### Scenario: A low-value work travels without insurance
- **WHEN** staff activate a loan for a work worth less than EUR 10,000 without insurance
- **THEN** the system accepts the activation and records that insurance was not required

#### Scenario: A work at the insurance threshold requires insurance
- **WHEN** staff attempt to activate a loan for a work worth EUR 10,000 or more without insurance
- **THEN** the system rejects activation until insurance is recorded

## ADDED Requirements

### Requirement: Incoming and outgoing loan direction
The system SHALL distinguish incoming loans from outgoing loans and SHALL apply the same lifecycle controls to both directions.

#### Scenario: Staff registers an outgoing loan
- **WHEN** authorized staff register a loan in which the museum lends an artwork to another institution
- **THEN** the system records the loan as outgoing and associates the external institution as the borrower

#### Scenario: Staff registers an incoming loan
- **WHEN** authorized staff register a loan in which the museum borrows an artwork from another institution
- **THEN** the system records the loan as incoming and associates the museum as the borrower

### Requirement: Loan eligibility exclusions
The system SHALL reject a loan request for a work classified by the museum as most fragile or most valuable.

#### Scenario: A fragile work is requested
- **WHEN** authorized staff request a loan for a work classified as most fragile
- **THEN** the system rejects the request and identifies the exclusion

#### Scenario: A valuable work is requested
- **WHEN** authorized staff request a loan for a work classified as most valuable
- **THEN** the system rejects the request and identifies the exclusion

### Requirement: Regional heritage authorization
The system SHALL require recorded authorization under regional heritage law before a work leaves the region.

#### Scenario: Authorization is recorded
- **WHEN** authorized staff record valid regional heritage authorization for a loan
- **THEN** the system accepts the authorization and associates it with the loan

#### Scenario: Authorization is missing
- **WHEN** staff attempt to activate a loan that leaves the region without recorded regional heritage authorization
- **THEN** the system rejects activation until valid authorization is recorded

### Requirement: Borrower-provided insured value and certificate
The system SHALL require the borrower to provide the insured value and an insurance certificate naming the museum as beneficiary whenever insurance is required.

#### Scenario: Required insurance evidence is provided
- **WHEN** a borrower provides the insured value and an insurance certificate naming the museum as beneficiary for an insured loan
- **THEN** the system accepts the evidence and associates it with the loan

#### Scenario: Insurance certificate omits the museum
- **WHEN** a borrower provides an insurance certificate that does not name the museum as beneficiary
- **THEN** the system rejects the certificate and requires the museum to be named as beneficiary

#### Scenario: Insured value is missing
- **WHEN** staff attempt to activate an insured loan without the borrower-provided insured value
- **THEN** the system rejects activation until the insured value is provided

### Requirement: Borrower personal data protection
The system SHALL limit borrower personal data to the identity and contact details needed for the loan, restrict access to authorized staff, and retain it only for the configured loan-data period.

#### Scenario: Authorized staff view borrower data
- **WHEN** authorized staff view a loan that requires borrower contact
- **THEN** the system displays only the borrower identity and contact details needed for that loan

#### Scenario: Unauthorized user accesses borrower data
- **WHEN** a user without loan administration permission attempts to view borrower personal data
- **THEN** the system denies access and does not disclose the data

#### Scenario: Loan-data retention expires
- **WHEN** the configured loan-data retention period ends
- **THEN** the system removes or anonymizes borrower personal data while preserving non-personal loan history

### Requirement: Required loan paperwork
The system SHALL track the loan agreement, condition report, insurance certificate when required, and barcode label for every loan.

#### Scenario: All required paperwork is complete
- **WHEN** authorized staff complete the loan agreement, condition report, required insurance certificate, and barcode label
- **THEN** the system marks the loan paperwork complete

#### Scenario: Required paperwork is incomplete
- **WHEN** authorized staff view or attempt to activate a loan with one or more required paperwork items missing
- **THEN** the system identifies each missing item and prevents activation until the item is complete

#### Scenario: Insurance certificate is not required
- **WHEN** a loan is for a work worth less than EUR 10,000 and the system records insurance as not required
- **THEN** the system excludes the insurance certificate from the required-paperwork list

### Requirement: Per-loan status reports
The system SHALL provide an authorized staff member with a current status report for each loan.

#### Scenario: Staff requests a loan status report
- **WHEN** authorized staff request the status report for a current or historical loan
- **THEN** the system displays the loan direction, current status, dates, borrower, eligibility, authorization, insurance, transport, paperwork, courier, and return information available for that loan

### Requirement: Current-loans dashboard
The system SHALL provide authorized staff with a dashboard of current loans and their status.

#### Scenario: Staff opens the current-loans dashboard
- **WHEN** authorized staff open the dashboard
- **THEN** the system lists all active and overdue loans with direction, borrower, artwork, current status, agreed return date, and incomplete required paperwork

#### Scenario: A loan is no longer current
- **WHEN** a loan is recorded as returned or cancelled
- **THEN** the system removes it from the current-loans dashboard while retaining it in loan history
