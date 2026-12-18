## MODIFIED Requirements

### Requirement: Only museum users can sign in
The system SHALL allow only staff of the registrar's office, the director, the four curators and the conservator to sign in, and SHALL NOT allow borrowers to sign in.

#### Scenario: Registered user
- **WHEN** a curator signs in with valid credentials
- **THEN** the system gives access to the loan information

#### Scenario: Unknown person
- **WHEN** a person who is not a registered user tries to sign in
- **THEN** the system refuses access

#### Scenario: Director signs in
- **WHEN** the director signs in with valid credentials
- **THEN** the system gives access to the loan information

#### Scenario: Borrower tries to sign in
- **WHEN** a person from a borrowing museum tries to sign in
- **THEN** the system refuses access

### Requirement: Non-registrars can read loan information
The system SHALL allow the director, the curators and the conservator to view loan information without changing loan documents. Recording a review, such as a curator's agreement or the conservator's check, is not a change to a loan document.

#### Scenario: Curator consults a loan
- **WHEN** a curator opens a loan
- **THEN** the system shows its documents and history in read-only form

#### Scenario: Director consults a loan
- **WHEN** the director opens a loan
- **THEN** the system shows its documents and history in read-only form

#### Scenario: Conservator records a check
- **WHEN** the conservator records the result of a check on a loan
- **THEN** the system stores the result next to the loan
- **AND** leaves the loan documents unchanged
