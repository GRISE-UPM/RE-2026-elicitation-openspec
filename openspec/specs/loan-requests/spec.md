# loan-requests Specification

## Purpose

Enable the museum to record and review incoming requests to borrow artworks for exhibitions.

## Requirements

### Requirement: Record incoming loan requests

The system SHALL allow registrar's office staff to record incoming artwork loan requests, including the borrowing institution, its institution type, the requested artwork or artworks, the exhibition opening date, and the request receipt date.

The system SHALL make recorded requests available to museum staff involved in the loan review process.

#### Scenario: Staff records a request

- **WHEN** a registrar's office staff member records an incoming loan request
- **THEN** the system SHALL retain the request and its recorded information
- **AND** make the request available for review

### Requirement: Borrower eligibility

The system SHALL identify museums, foundations, and public institutions as eligible borrower types and all other borrower types as ineligible.

#### Scenario: Eligible institution type

- **WHEN** a request identifies the borrower as a museum, foundation, or public institution
- **THEN** the system SHALL identify the borrower as eligible under the institution-type rule

#### Scenario: Ineligible institution type

- **WHEN** a request identifies a borrower outside the three permitted categories
- **THEN** the system SHALL identify the borrower as ineligible under the institution-type rule

### Requirement: Advance notice

The system SHALL determine whether a loan request was received at least thirty days before the exhibition opening date.

#### Scenario: Exactly thirty days before opening

- **WHEN** the museum receives a request exactly thirty days before the exhibition opening date
- **THEN** the system SHALL identify the request as meeting the advance-notice rule

#### Scenario: Fewer than thirty days before opening

- **WHEN** the museum receives a request fewer than thirty days before the exhibition opening date
- **THEN** the system SHALL identify the request as not meeting the advance-notice rule

#### Scenario: More than thirty days before opening

- **WHEN** the museum receives a request more than thirty days before the exhibition opening date
- **THEN** the system SHALL identify the request as meeting the advance-notice rule