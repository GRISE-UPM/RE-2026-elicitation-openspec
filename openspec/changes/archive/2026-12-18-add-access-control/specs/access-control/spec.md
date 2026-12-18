## ADDED Requirements

### Requirement: Only museum users can sign in
The system SHALL allow only staff of the registrar's office, the four curators and the conservator to sign in.

#### Scenario: Registered user
- **WHEN** a curator signs in with valid credentials
- **THEN** the system gives access to the loan information

#### Scenario: Unknown person
- **WHEN** a person who is not a registered user tries to sign in
- **THEN** the system refuses access

### Requirement: Only the registrar's office changes loan documents
The system SHALL allow only users from the registrar's office to create or change loan documents.

#### Scenario: Registrar edits a document
- **WHEN** a registrar's office user changes a loan agreement
- **THEN** the system saves the change

#### Scenario: Non-registrar tries to edit
- **WHEN** a curator tries to change a loan agreement
- **THEN** the system refuses the change
- **AND** leaves the document as it was

### Requirement: Non-registrars can read loan information
The system SHALL allow curators and the conservator to view loan information without changing it.

#### Scenario: Curator consults a loan
- **WHEN** a curator opens a loan
- **THEN** the system shows its documents and history in read-only form

### Requirement: Loan records cannot be deleted
The system SHALL NOT allow any user to delete a loan record once it is created.

#### Scenario: Registrar tries to delete
- **WHEN** a registrar's office user tries to delete a loan record
- **THEN** the system refuses the action
- **AND** the record remains available
