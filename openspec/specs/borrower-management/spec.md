# borrower-management Specification

## Purpose

Maintain borrower institution records and identify institution categories that are eligible to borrow artworks.

## Requirements

### Requirement: Borrower records contain required identifying fields
The system SHALL maintain borrower institution records containing the borrower's name, address, contact details, and previous loan history.

#### Scenario: Recording a new borrower
- **WHEN** a new borrowing institution is recorded
- **THEN** the system SHALL store its name, address, and contact details.

#### Scenario: Existing borrower loan history
- **WHEN** a borrower has previously borrowed artworks from the museum
- **THEN** the system SHALL maintain a record of its previous loans.

#### Scenario: First-time borrower
- **WHEN** a borrower has no previous loans with the museum
- **THEN** its loan history SHALL be empty.

### Requirement: Borrowing eligibility is limited to eligible institution categories
The system SHALL consider only museums, foundations, and public institutions eligible to borrow artworks based on their institution category.

#### Scenario: Museum is eligible
- **WHEN** a borrower institution category is museum
- **THEN** the institution SHALL satisfy the borrower category eligibility criterion.

#### Scenario: Foundation is eligible
- **WHEN** a borrower institution category is foundation
- **THEN** the institution SHALL satisfy the borrower category eligibility criterion.

#### Scenario: Public institution is eligible
- **WHEN** a borrower institution category is public institution
- **THEN** the institution SHALL satisfy the borrower category eligibility criterion.

#### Scenario: Ineligible institution category
- **WHEN** a borrower belongs to a category other than museum, foundation, or public institution
- **THEN** the system SHALL consider the institution ineligible to borrow artworks.
