# Spec Delta

## Purpose

Maintain borrower institution records and identify institution categories that are eligible to borrow artworks.

## ADDED Requirements

### Requirement: Borrower records contain required identifying fields
The system SHALL maintain borrower institution records containing the borrower's name, address, contact details, and previous loan history.

#### Scenario: Record includes all required fields
- **WHEN** a borrower institution record is maintained
- **THEN** the record includes the borrower's name, address, contact details, and previous loan history

### Requirement: Borrowing eligibility is limited to eligible institution categories
The system SHALL consider museums, foundations, and public institutions eligible to borrow artworks.

#### Scenario: Museum is eligible
- **WHEN** a borrower institution category is museum
- **THEN** the institution is eligible to borrow artworks

#### Scenario: Foundation is eligible
- **WHEN** a borrower institution category is foundation
- **THEN** the institution is eligible to borrow artworks

#### Scenario: Public institution is eligible
- **WHEN** a borrower institution category is public institution
- **THEN** the institution is eligible to borrow artworks
