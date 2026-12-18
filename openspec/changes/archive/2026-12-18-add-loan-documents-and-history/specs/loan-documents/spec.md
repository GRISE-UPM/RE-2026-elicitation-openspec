## ADDED Requirements

### Requirement: Loan agreement
The system SHALL keep a loan agreement for each approved loan, containing the barcode of the work, the borrower's name, the lender's name, the dates, the loan terms and the contact information.

#### Scenario: Record an agreement
- **WHEN** a registrar's office user records the loan agreement of an approved loan
- **THEN** the system stores it with the loan
- **AND** records the date it was stored

### Requirement: Condition report made before the work leaves
The system SHALL keep a condition report of each work made before it leaves the museum, so that it can be compared with the work when it returns.

#### Scenario: Report stored before shipment
- **WHEN** a condition report made before departure is recorded for a loan
- **THEN** the system stores it with the loan
- **AND** shows it as the reference for the check on return

### Requirement: Condition report at the borrower's venue
The system SHALL keep the condition report that the borrower writes, with photographs, when the work arrives.

#### Scenario: Borrower report received
- **WHEN** the borrower's arrival report with photographs is recorded
- **THEN** the system stores the report and the photographs with the loan
- **AND** records the date the report was received

### Requirement: Insurance certificate
The system SHALL record the insurance certificate that the borrower sends within one week after the work arrives, and whether it names the museum as beneficiary.

#### Scenario: Certificate on time
- **WHEN** the certificate is recorded within seven days after the work arrived and names the museum as beneficiary
- **THEN** the system stores it with the loan
- **AND** marks the insurance of the loan as complete

#### Scenario: Wrong beneficiary
- **WHEN** a certificate is recorded that does not name the museum as beneficiary
- **THEN** the system marks the insurance of the loan as not valid
- **AND** shows the loan to registrar's office users as needing action

#### Scenario: Certificate late
- **WHEN** seven days have passed since the work arrived and no certificate is recorded
- **THEN** the system shows the loan as overdue for insurance

### Requirement: All documents of a loan in one place
The system SHALL show the request, the loan agreement, the condition reports and the insurance certificate of a loan together on one screen.

#### Scenario: Find the paperwork
- **WHEN** a user opens a loan
- **THEN** the system lists every document stored for that loan with its date
