# loan-approval Specification

## Purpose

Enables the system to record the initial and final approvals required for each artwork loan.

## Requirements

### Requirement: Record initial loan approval

The system SHALL record the initial approval of each artwork loan by the head of the registrar's office.

#### Scenario: Head of registrar's office provides initial approval

- **WHEN** the head of the registrar's office approves an artwork loan
- **THEN** the system SHALL record that initial approval for the artwork loan

### Requirement: Record final loan approval

The system SHALL record the final approval of each artwork loan by the museum director.

#### Scenario: Museum director provides final approval

- **WHEN** the museum director approves an artwork loan
- **THEN** the system SHALL record that final approval for the artwork loan

### Requirement: Require both loan approvals

The system SHALL associate both an initial approval and a final approval with each artwork loan.

#### Scenario: Both approvals are recorded

- **WHEN** the initial approval and final approval have been recorded for an artwork loan
- **THEN** the system SHALL show that the artwork loan has both required approvals
