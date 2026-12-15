# loan-extension Specification

## Purpose

Handles borrowers' requests to extend a loan and applies the museum's rules: one extension at most, of up to three months, approved by the committee.

## Requirements

### Requirement: Record an extension request
The system SHALL let the registrar record a borrower's request to extend a loan, with the new return date requested.

#### Scenario: Extension requested
- **WHEN** the registrar records an extension request for a loan with a new return date
- **THEN** the request is kept with the loan, pending the committee's decision

### Requirement: Only one extension per loan
The system SHALL NOT accept an extension request for a loan that has already been extended once.

#### Scenario: Second extension
- **GIVEN** a loan has already been extended once
- **WHEN** the registrar tries to record a new extension request
- **THEN** the system refuses it and explains that a loan can be extended only once

### Requirement: Extension of at most three months
The system SHALL NOT accept an extension request whose new return date is more than three months after the current return date.

#### Scenario: Extension too long
- **GIVEN** a loan's return date is 1 March
- **WHEN** the registrar records an extension request with a new return date of 15 June
- **THEN** the system refuses it and explains that the extension can be at most three months

### Requirement: Committee approval
The system SHALL change a loan's return date only after the committee has approved the extension request.

#### Scenario: Committee approves
- **GIVEN** a loan has a pending extension request
- **WHEN** the registrar records the committee's approval
- **THEN** the loan's return date becomes the new date requested

#### Scenario: Committee rejects
- **GIVEN** a loan has a pending extension request
- **WHEN** the registrar records that the committee has rejected it
- **THEN** the loan keeps its current return date
- **AND** the rejected request does not count as the loan's one extension
