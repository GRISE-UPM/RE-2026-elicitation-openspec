# loan-documents Specification

## Purpose

Keeps the documents that belong to a loan together with that loan, where every user can find them.

## Requirements

### Requirement: Attach a document to a loan
The system SHALL let any signed-in user attach a document to a loan. The system SHALL record who attached it and when.

#### Scenario: Staff member attaches a document
- **GIVEN** a signed-in registrar's office staff member and a loan
- **WHEN** they attach a document to the loan
- **THEN** the system keeps the document with the loan
- **AND** records who attached it and when

### Requirement: See a loan's documents
The system SHALL let any signed-in user see and open the documents attached to a loan.

#### Scenario: Curator opens a document
- **GIVEN** a loan with an attached document
- **WHEN** a signed-in curator opens the loan's documents
- **THEN** the system lists the document
- **AND** lets the curator open it
