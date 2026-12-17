# notifications Specification

## Purpose

Support automatic loan reminders and notifications for relevant stakeholders.

## Requirements

### Requirement: Automatic reminders and notifications

The system SHALL support automatic reminders and notifications about artwork loans and their status for the museum team, the borrower, and the insurance company.

#### Scenario: Automatic communication
- **WHEN** an established circumstance calls for a loan reminder or notification
- **THEN** the system SHALL support automatically sending it to the relevant recipient or recipients

#### Scenario: Relevant recipients differ
- **WHEN** different loan circumstances call for different recipients
- **THEN** the system SHALL support sending the applicable automatic reminder or notification to the relevant recipient or recipients

