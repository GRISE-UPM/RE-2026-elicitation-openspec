# Spec Delta

## Purpose

Support recording, timing, review, approval, and overlap handling for artwork loan requests received by the registrar's office.

## ADDED Requirements

### Requirement: Loan requests capture exhibition and artwork details
The system SHALL support loan requests received by email or online form and SHALL record exhibition details, requested artworks, and requested borrowing dates.

#### Scenario: Request arrives by email
- **WHEN** a loan request is received by email
- **THEN** the system records the exhibition details, requested artworks, and requested borrowing dates

#### Scenario: Request arrives through an online form
- **WHEN** a loan request is received through an online form
- **THEN** the system records the exhibition details, requested artworks, and requested borrowing dates

### Requirement: Loan requests meet the submission deadline
The system SHALL require each loan request to arrive at least 30 days before the exhibition opening.

#### Scenario: Request arrives early enough
- **WHEN** a loan request arrives 30 or more days before exhibition opening
- **THEN** the system accepts the request

#### Scenario: Request arrives too late
- **WHEN** a loan request arrives fewer than 30 days before exhibition opening
- **THEN** the system does not accept the request

### Requirement: Loan requests are reviewed for approximately 60 days
The system SHALL support reviewing a loan request over an approximately 60-day period.

#### Scenario: Review period is recorded
- **WHEN** a loan request enters review
- **THEN** the system records an approximately 60-day review period

### Requirement: Loan approval includes regional authorisation review
Every loan SHALL require approval from the head of the registrar's office, who SHALL check the required authorisation for taking artworks outside the region.

#### Scenario: Approval with required authorisation
- **WHEN** the head of the registrar's office has checked the required authorisation
- **THEN** the head can approve the loan

### Requirement: Overlapping requests use artwork return-date priority
When loan requests overlap, priority SHALL depend on which exhibition is closer to the artwork's return date.

#### Scenario: One overlapping exhibition is closer
- **WHEN** overlapping requests concern the same artwork and one exhibition is closer to the artwork's return date
- **THEN** that exhibition has priority

#### Scenario: Overlap ambiguity remains unresolved
- **WHEN** an overlap does not provide enough information to determine priority by closeness to the artwork's return date
- **THEN** the system leaves the priority unresolved rather than applying an invented decision rule
