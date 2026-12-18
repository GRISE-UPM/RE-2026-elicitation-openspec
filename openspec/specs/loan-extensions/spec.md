# loan-extensions Specification

## Purpose

Support requests to extend artwork loans within the stated duration and approval limits.

## Requirements

### Requirement: Extension requests

The system SHALL support recording requests to extend an artwork loan, including the request date and scheduled return date applicable when the request was made, so staff can assess its timing.

#### Scenario: Extension requested
- **WHEN** an extension of an artwork loan is requested
- **THEN** the system SHALL support recording the request together with its request date and applicable scheduled return date

#### Scenario: Staff reviews request timing
- **WHEN** staff review an extension request
- **THEN** the system SHALL make the recorded request date and applicable scheduled return date available for comparison

### Requirement: Single extension

An artwork loan SHALL be extended no more than once.

#### Scenario: Already extended loan
- **WHEN** an artwork loan has already been extended once
- **THEN** a further extension SHALL NOT be granted

### Requirement: Extension duration

An extension SHALL be for no more than three months.

#### Scenario: Three-month extension
- **WHEN** a proposed extension is for exactly three months
- **THEN** the duration SHALL meet the three-month maximum

#### Scenario: More than three months
- **WHEN** a proposed extension is longer than three months
- **THEN** the duration SHALL NOT meet the three-month maximum

#### Scenario: Less than three months
- **WHEN** a proposed extension is shorter than three months
- **THEN** the duration SHALL meet the three-month maximum

### Requirement: Committee approval

A loan extension SHALL require committee approval.

#### Scenario: Committee decision
- **WHEN** an extension is considered
- **THEN** committee approval SHALL be required for the extension

#### Scenario: Approval not granted
- **WHEN** committee approval is not granted
- **THEN** the extension SHALL NOT be granted
