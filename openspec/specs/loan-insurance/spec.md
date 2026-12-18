# loan-insurance Specification

## Purpose

Manages artwork loan insurance valuation, nail-to-nail coverage periods, €10,000 low-value exemptions, beneficiary and certificate deadlines, and accounting system synchronization.

## Requirements

### Requirement: Borrower-declared insured valuation
The system SHALL record the insured value declared by the borrowing museum for each artwork in a loan and SHALL use that value as the insured amount.

#### Scenario: Record insured value from borrower
- **WHEN** a registrar enters the positive monetary value in euros declared by the borrowing museum for a loaned artwork
- **THEN** the system stores that amount as the loan's insured value

#### Scenario: Reject invalid insured value
- **WHEN** a user attempts to save an insured value that is zero, negative, or non-numeric
- **THEN** the system rejects the entry and prompts for a valid positive monetary amount in euros

### Requirement: Low-value insurance exemption threshold
The system SHALL mark artworks valued strictly below €10,000 as exempt from mandatory insurance and SHALL require insurance for artworks valued at €10,000 or more.

#### Scenario: Artwork below 10,000 euros travels without insurance
- **WHEN** a loan records an artwork insured value strictly less than €10,000
- **THEN** the system marks insurance as optional and allows the loan to proceed without an insurance certificate

#### Scenario: Artwork valued at 10,000 euros or more requires insurance
- **WHEN** a loan records an artwork insured value of €10,000 or greater
- **THEN** the system marks insurance as mandatory for that loan

### Requirement: Nail-to-nail insurance coverage period
The system SHALL require every insured loan's policy dates to cover the artwork continuously from the moment it leaves the lending museum's gallery until it is returned to the museum's wall.

#### Scenario: Accept complete nail-to-nail coverage dates
- **WHEN** an insurance policy's start date is on or before gallery departure and its end date is on or after return to the museum wall
- **THEN** the system marks the coverage period as compliant

#### Scenario: Reject policy with coverage gap
- **WHEN** an insurance policy starts after gallery departure or expires before the artwork returns to the museum wall
- **THEN** the system flags a coverage gap and blocks marking insurance as compliant

#### Scenario: Re-validate coverage when a loan is extended
- **GIVEN** an insured loan is approved for an extension with a new return date
- **WHEN** the existing policy end date precedes the new return date
- **THEN** the system marks insurance coverage as needing renewal and notifies the registrar's office

### Requirement: Insurance certificate deadline and beneficiary verification
The system SHALL track submission of the borrower's insurance certificate within 7 calendar days after artwork arrival and MUST verify that the lending museum is named as beneficiary.

#### Scenario: Accept valid certificate received within seven days
- **GIVEN** an insured artwork arrived at the borrowing museum
- **WHEN** the registrar records an insurance certificate received within 7 calendar days of arrival that names the lending museum as beneficiary
- **THEN** the system marks the insurance certificate requirement as satisfied

#### Scenario: Reject certificate without lending museum as beneficiary
- **WHEN** a registrar attempts to validate an insurance certificate that does not name the lending museum as beneficiary
- **THEN** the system rejects validation and flags the missing beneficiary requirement

#### Scenario: Alert when insurance certificate is overdue
- **GIVEN** an insured artwork arrived at the borrowing museum and no valid certificate has been recorded
- **WHEN** 7 calendar days elapse after the arrival date
- **THEN** the system flags the insurance certificate as overdue and alerts the registrar's office

### Requirement: Accounting system integration
The system SHALL synchronize loan insurance valuation and financial reference records with the museum's existing accounting system.

#### Scenario: Synchronize loan financial reference to accounting
- **WHEN** an insured loan is approved or updated with a new insured value or extension
- **THEN** the system transmits the updated loan reference and valuation data to the accounting system

#### Scenario: Handle accounting system unavailability
- **WHEN** the accounting system cannot be reached during synchronization
- **THEN** the system preserves the insurance record locally, queues the update for retry, and notifies the registrar's office
