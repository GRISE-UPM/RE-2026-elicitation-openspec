# loan-documents Specification

## Purpose

Keeps the paperwork of each loan, such as the loan agreement and insurance documents, together with the loan so that the registrar can find it quickly.

## Requirements

### Requirement: Attach documents to a loan
The system SHALL let the registrar attach documents to a loan, stating the type of each document (for example, loan agreement or insurance document).

#### Scenario: Loan agreement attached
- **WHEN** the registrar attaches the signed loan agreement to a loan
- **THEN** the document appears among the loan's documents with the type "loan agreement"

### Requirement: Find the documents of a loan
The system SHALL show all the documents of a loan when the registrar opens the loan, or searches for it by borrowing institution or by artwork.

#### Scenario: Search by artwork
- **GIVEN** an artwork is part of a loan that has an insurance document attached
- **WHEN** the registrar searches by that artwork
- **THEN** the system shows the loan and its documents, including the insurance document

### Requirement: Loans with artworks without insurance
The system SHALL point out to the registrar every loan in progress that has at least one artwork without an insurance document attached.

#### Scenario: Artwork without insurance
- **GIVEN** a loan of two artworks has an insurance document for only one of them
- **WHEN** the registrar opens the loan or the list of loans in progress
- **THEN** the system warns that the loan has an artwork without insurance and names that artwork
