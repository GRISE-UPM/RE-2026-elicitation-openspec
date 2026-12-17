# loan-approval Specification

## Purpose

Support review and approval of artwork loan requests by the museum.

## Requirements

### Requirement: Curator review

The system SHALL support curators in reviewing requests, assessing artwork eligibility, and communicating approval or rejection to the head of the registrar's office.

#### Scenario: Curator communicates review
- **WHEN** a curator reviews a request and assesses artwork eligibility
- **THEN** the system SHALL support communicating the curator's approval or rejection to the head of the registrar's office

### Requirement: Registrar approval

The system SHALL support approval of every loan by the head of the registrar's office.

#### Scenario: Registrar approves a loan
- **WHEN** the head of the registrar's office approves a loan
- **THEN** the system SHALL support recording that approval

#### Scenario: Approval is required
- **WHEN** a loan is considered for approval
- **THEN** the system SHALL identify approval by the head of the registrar's office as required

### Requirement: High-value artwork decisions

The system SHALL support the director's decision and committee input for loans involving artworks worth more than 100,000 euros.

#### Scenario: Artwork exceeds the threshold
- **WHEN** a loan involves an artwork worth more than 100,000 euros
- **THEN** the system SHALL support the director's decision and committee input

#### Scenario: Artwork at the threshold
- **WHEN** an artwork is worth exactly 100,000 euros
- **THEN** the system SHALL NOT apply the more-than-100,000-euro rule to that artwork
