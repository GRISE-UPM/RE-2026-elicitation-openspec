# loan-documents Specification

## Purpose

Keeps the documents of each approved loan together: the loan agreement generated on approval, the reference condition report for the return check, the borrower's report on arrival and the insurance certificate; shows when the insurance is missing, late or not valid; and corrects documents only by notes that keep the original.

## Requirements

### Requirement: Loan agreement
The system SHALL generate the loan agreement automatically when a loan is approved, containing the barcode of the work, the borrower's name, the lender's name, the dates, the loan terms and the contact information, and SHALL keep it with the loan.

#### Scenario: Record an agreement
- **WHEN** the head of the registrar's office approves a loan
- **THEN** the system generates the loan agreement from the data of the request
- **AND** stores it with the loan with the date it was generated

#### Scenario: Agreement cannot be generated
- **WHEN** the data needed for the agreement is missing
- **THEN** the system tells the user which data is missing
- **AND** does not store an incomplete agreement

### Requirement: Reference condition report for the return check
The system SHALL keep with each loan the condition report that the conservator uses as the reference when the work returns, together with the name of its author and the date it was written.

#### Scenario: Report stored before shipment
- **WHEN** a condition report is recorded as the reference for a loan
- **THEN** the system stores it with its author and date
- **AND** shows it as the reference for the check on return

#### Scenario: No reference report
- **WHEN** a work is returned and no reference condition report is stored for the loan
- **THEN** the system shows the loan as lacking a reference for the check on return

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

### Requirement: Corrections by note
The system SHALL allow the head of the registrar's office to correct a document by adding a note that says what was wrong and when it was corrected, and SHALL keep the original content.

#### Scenario: Head corrects a mistake
- **WHEN** the head of the registrar's office adds a correction note to a document
- **THEN** the system stores the note with the date
- **AND** keeps the earlier content of the document

#### Scenario: Another user tries to correct
- **WHEN** a curator tries to add a correction note to a loan document
- **THEN** the system refuses the action
