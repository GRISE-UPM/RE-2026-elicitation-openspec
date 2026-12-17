# loan-decisions Specification

## Purpose

Lets the head of the registrar's office approve or reject each loan request, and nobody else.

## Requirements

### Requirement: Head of the registrar's office decides every loan
The system SHALL let the head of the registrar's office approve or reject every loan request pending a decision, and SHALL record the decision.

#### Scenario: Head approves a request
- **GIVEN** a loan request pending a decision
- **WHEN** the head of the registrar's office approves it
- **THEN** the system records the request as approved

#### Scenario: Head rejects a request
- **GIVEN** a loan request pending a decision
- **WHEN** the head of the registrar's office rejects it
- **THEN** the system records the request as rejected

### Requirement: No one else decides on a loan
The system SHALL NOT let anyone other than the head of the registrar's office approve or reject a loan request.

#### Scenario: Another staff member tries to decide
- **GIVEN** a loan request pending a decision
- **WHEN** a staff member who is not the head of the registrar's office tries to approve or reject it
- **THEN** the system refuses the action
- **AND** the request stays pending a decision
