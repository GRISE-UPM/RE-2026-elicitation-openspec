# loan-requests Specification

## Purpose

Register the loan requests that other institutions send to the museum, check that they can be considered, and keep all the information about each loan in one place.

## Requirements

### Requirement: Request registration

The system SHALL register each loan request with the title of the work, the artist's name, the requesting institution, the date the request was received and the opening date of the exhibition.

#### Scenario: Complete request

- **WHEN** the registrar's office enters a request with all the required data
- **THEN** the system registers the request

#### Scenario: Missing data

- **WHEN** the registrar's office enters a request without the title, the artist, the institution, the date received or the opening date
- **THEN** the system does not register the request
- **AND** it shows which data is missing

### Requirement: Eligible borrowers

The system SHALL accept loan requests only from museums, foundations and public institutions.

#### Scenario: Eligible institution

- **WHEN** a request comes from a museum, a foundation or a public institution
- **THEN** the system accepts the borrower

#### Scenario: Private collector or company

- **WHEN** a request comes from a private collector or a company
- **THEN** the system refuses the request
- **AND** it states that only museums, foundations and public institutions can borrow

### Requirement: Minimum notice

Requests MUST be received at least 30 days before the opening of the exhibition. The system SHALL mark a request received later as late and SHALL leave the decision on it to the head of the registrar's office.

#### Scenario: Exactly 30 days before

- **WHEN** a request is received 30 days before the opening
- **THEN** the system records the request as received in time

#### Scenario: Less than 30 days before

- **WHEN** a request is received 29 days before the opening
- **THEN** the system marks the request as late
- **AND** it asks the head of the registrar's office to decide whether to consider it

### Requirement: Single loan record

The system SHALL keep the information and the documents of each loan together in one record that the registrar's office can search by work, artist or borrowing institution.

#### Scenario: Find a loan

- **WHEN** the registrar's office searches for a work, an artist or an institution
- **THEN** the system lists the matching loans
- **AND** each loan gives access to its information and documents
