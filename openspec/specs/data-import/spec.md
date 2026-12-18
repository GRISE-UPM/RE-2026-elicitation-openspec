# data-import Specification

## Purpose

Lets the registrar's office load the museum's past and current loans, with their dates and documents, from its paper files and spreadsheets, and keeps the imported loans like any other loan record.

## Requirements

### Requirement: Import past loans
The system SHALL allow users from the registrar's office to load past and current loans from the museum's paper files and spreadsheets, with their dates and documents.

#### Scenario: Loan imported
- **WHEN** a registrar's office user imports a past loan with its dates and documents
- **THEN** the system creates a loan record with that information
- **AND** shows it in the history of loans

#### Scenario: Missing information
- **WHEN** a past loan is imported without a date or a document the system requires
- **THEN** the system tells the user what is missing
- **AND** lets the user import the loan marked as incomplete

### Requirement: Imported loans are kept
The system SHALL treat imported loans like any other loan record, so that nobody can delete them.

#### Scenario: Delete an imported loan
- **WHEN** a user tries to delete an imported loan
- **THEN** the system refuses the action
