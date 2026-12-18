## RENAMED Requirements

- FROM: `### Requirement: Condition report made before the work leaves`
- TO: `### Requirement: Reference condition report for the return check`

## MODIFIED Requirements

### Requirement: Reference condition report for the return check
The system SHALL keep with each loan the condition report that the conservator uses as the reference when the work returns, together with the name of its author and the date it was written.

#### Scenario: Report stored before shipment
- **WHEN** a condition report is recorded as the reference for a loan
- **THEN** the system stores it with its author and date
- **AND** shows it as the reference for the check on return

#### Scenario: No reference report
- **WHEN** a work is returned and no reference condition report is stored for the loan
- **THEN** the system shows the loan as lacking a reference for the check on return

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

## ADDED Requirements

### Requirement: Corrections by note
The system SHALL allow the head of the registrar's office to correct a document by adding a note that says what was wrong and when it was corrected, and SHALL keep the original content.

#### Scenario: Head corrects a mistake
- **WHEN** the head of the registrar's office adds a correction note to a document
- **THEN** the system stores the note with the date
- **AND** keeps the earlier content of the document

#### Scenario: Another user tries to correct
- **WHEN** a curator tries to add a correction note to a loan document
- **THEN** the system refuses the action
