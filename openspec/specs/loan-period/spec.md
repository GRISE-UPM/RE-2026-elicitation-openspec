# loan-period Specification

## Purpose

Control how long a work can be away from the museum, when it must come back and under which conditions the loan can be extended.

## Requirements

### Requirement: Maximum duration

The system SHALL NOT allow a loan to be agreed for more than six months.

#### Scenario: Within the limit

- **WHEN** the registrar's office sets a loan period of six months or less
- **THEN** the system accepts the period and records the return date

#### Scenario: Over the limit

- **WHEN** the registrar's office sets a loan period of more than six months
- **THEN** the system does not accept the period

### Requirement: Single extension

The system SHALL allow a loan to be extended only once, and for three months at most.

#### Scenario: First extension

- **GIVEN** a loan that has never been extended
- **WHEN** an extension of three months or less is requested
- **THEN** the system sends the request to the committee

#### Scenario: Second extension

- **GIVEN** a loan that has already been extended
- **WHEN** another extension is requested
- **THEN** the system refuses the request

#### Scenario: Extension too long

- **WHEN** an extension of more than three months is requested
- **THEN** the system refuses the request

### Requirement: Committee approval of extensions

The system SHALL change the return date only after the committee approves the extension.

#### Scenario: Extension approved

- **WHEN** the committee approves the extension
- **THEN** the system updates the return date

#### Scenario: Extension refused

- **WHEN** the committee refuses the extension
- **THEN** the return date does not change

### Requirement: Extension requested after the return date

The system SHALL accept an extension request even when the return date has already passed.

#### Scenario: Late extension request

- **GIVEN** a loan whose return date has passed and that has never been extended
- **WHEN** an extension of three months or less is requested
- **THEN** the system sends the request to the committee
