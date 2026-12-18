# loan-user-accounts Specification

## Purpose

Maintains accounts for borrowing institutions and museum staff involved in artwork loans, so loan requests and loans can be recorded with the relevant people and organization.

## Requirements

### Requirement: Borrowing institution accounts can be used to record loans
The system SHALL allow borrowing institutions to create accounts and associate their loan requests and loans with those accounts.

#### Scenario: Institution records a request and loan against its account
- **GIVEN** a borrowing institution has an account
- **WHEN** a loan request or loan is recorded for that institution
- **THEN** the system associates the request or loan with the institution's account

### Requirement: Institution accounts store contact and optional institution details
The system SHALL store the contact person's name and email address for a borrowing institution account and SHALL allow the institution's name and contact details to be recorded.

#### Scenario: Institution account records its contact person
- **WHEN** a borrowing institution creates an account with the contact person's name and email address
- **THEN** the system stores the name and email address with that account

#### Scenario: Institution details are omitted
- **WHEN** a borrowing institution creates an account without providing its own name or contact details
- **THEN** the system can still store the account with the contact person's name and email address

#### Scenario: Institution details are provided
- **WHEN** a borrowing institution creates an account and provides its name and contact details
- **THEN** the system stores those institution details with that account

### Requirement: Museum staff accounts record names and titles or roles
The system SHALL support accounts for registrar staff, curators, the conservator, and the director, and SHALL store each staff member's name and title or role.

#### Scenario: Staff account is created
- **WHEN** an account is created for registrar staff, a curator, the conservator, or the director with the staff member's name and title or role
- **THEN** the system stores the name and title or role with that account
