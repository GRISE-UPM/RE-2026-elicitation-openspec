# loan-access Specification

## Purpose

Restricts the loan system to the museum roles named for this work while making loan information available to those users during concurrent work.

## Requirements

### Requirement: Restrict system access to authorised staff roles
The system SHALL restrict access to registrar's office staff, curators, the conservator, and the director.

#### Scenario: User belongs to an authorised role
- **WHEN** a registrar's office staff member, curator, conservator, or director accesses the system
- **THEN** the system permits access in accordance with that user's assigned permissions

#### Scenario: User does not belong to an authorised role
- **WHEN** a person outside the registrar's office staff, curators, conservator, and director attempts to access the system
- **THEN** the system denies access

### Requirement: Support simultaneous access
The system SHALL support simultaneous access by multiple authorised users.

#### Scenario: Multiple authorised users work at the same time
- **WHEN** two or more authorised users access the system simultaneously
- **THEN** the system allows each user to access loan information during the concurrent session

### Requirement: Present loan information consistently
The system SHALL provide authorised users with a consistent way to view loan information and its associated history and documents.

#### Scenario: Authorised user views loan information
- **WHEN** an authorised user opens a loan record
- **THEN** the system presents the loan information, history, and associated documents together
