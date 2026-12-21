# Spec Delta

## MODIFIED Requirements

### Requirement: Attach a document to a loan
The system SHALL let any signed-in user attach a document to a loan, saying its kind: loan agreement or other. Condition reports are recorded through `loan-condition`, not attached here. The system SHALL record who attached it and when.

#### Scenario: Staff member attaches a document
- **GIVEN** a signed-in registrar's office staff member and a loan
- **WHEN** they attach a document to the loan
- **THEN** the system keeps the document with the loan
- **AND** records who attached it and when

#### Scenario: Staff member attaches the loan agreement
- **GIVEN** a signed-in registrar's office staff member and a loan
- **WHEN** they attach the signed agreement as a loan agreement
- **THEN** the system keeps it with the loan as its loan agreement

### Requirement: See a loan's documents
The system SHALL show every signed-in user, on a loan's page, the documents attached to the loan with their kinds, and let them open each one. The condition reports recorded for the loan's works SHALL appear among them, with the kind condition report.

#### Scenario: Curator opens a document
- **GIVEN** a loan with an attached document
- **WHEN** a signed-in curator opens the loan's page
- **THEN** the system lists the document
- **AND** lets the curator open it

#### Scenario: Agreement and condition report on the loan's page
- **GIVEN** a loan with an attached loan agreement and a condition report recorded for its work
- **WHEN** a user opens the loan's page
- **THEN** the page lists the loan agreement and the condition report

## ADDED Requirements

### Requirement: Head of the registrar's office changes a document
The system SHALL let the head of the registrar's office change a loan's document by uploading a new version. The loan's page SHALL show the latest version. The system SHALL keep the earlier versions and record who changed the document and when.

#### Scenario: Head replaces the loan agreement
- **GIVEN** a loan with a loan agreement
- **WHEN** the head of the registrar's office uploads a corrected agreement
- **THEN** the loan's page shows the corrected agreement
- **AND** the system keeps the earlier one and records the change

### Requirement: No one else changes a document
The system SHALL NOT let anyone other than the head of the registrar's office change a document, and SHALL say why.

#### Scenario: Staff member tries to change a document
- **GIVEN** a loan with a loan agreement
- **WHEN** a registrar's office staff member tries to upload a new version
- **THEN** the system refuses
- **AND** says that only the head of the registrar's office can change a document
