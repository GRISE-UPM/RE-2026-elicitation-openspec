# Spec Delta

## Purpose

Enable the museum to record and review incoming requests to borrow artworks for exhibitions.

## ADDED Requirements

### Requirement: Record incoming loan requests
The system SHALL allow museum staff to record an incoming artwork loan request with the borrowing institution, its type, the requested artwork or artworks, the exhibition opening date, and the date the museum received the request. The system SHALL make recorded requests available to staff for review.

#### Scenario: Staff records a request
- **WHEN** staff record a request with those details
- **THEN** the system retains the request and makes its details available for review

### Requirement: Borrower eligibility
The system SHALL identify a request as ineligible when the borrower is not a museum, foundation, or public institution.

#### Scenario: Eligible institution type
- **WHEN** a request identifies the borrower as a museum, foundation, or public institution
- **THEN** the system identifies the borrower as eligible under the institution-type rule

#### Scenario: Other institution type
- **WHEN** a request identifies a borrower outside those three categories
- **THEN** the system identifies the borrower as ineligible under the institution-type rule

### Requirement: Advance notice
The system SHALL identify whether the museum received a loan request at least thirty calendar days before the exhibition opening date.

#### Scenario: Exactly thirty days before opening
- **WHEN** the museum received a request thirty calendar days before the exhibition opening date
- **THEN** the system identifies the request as meeting the advance-notice rule

#### Scenario: Fewer than thirty days before opening
- **WHEN** the museum received a request fewer than thirty calendar days before the exhibition opening date
- **THEN** the system identifies the request as not meeting the advance-notice rule

#### Scenario: More than thirty days before opening
- **WHEN** the museum received a request more than thirty calendar days before the exhibition opening date
- **THEN** the system identifies the request as meeting the advance-notice rule
