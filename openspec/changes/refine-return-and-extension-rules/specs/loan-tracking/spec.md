# Spec Delta

## ADDED Requirements

### Requirement: Late return fee

A late artwork return SHALL incur a fee of 100 euros per day. The system SHALL support determining the fee from the number of applicable late days.

#### Scenario: One late day
- **WHEN** an artwork is returned one applicable day late
- **THEN** the system SHALL determine a fee of 100 euros

#### Scenario: Multiple late days
- **WHEN** an artwork is returned three applicable days late
- **THEN** the system SHALL determine a fee of 300 euros

#### Scenario: On-time return
- **WHEN** an artwork is returned on or before its agreed return date
- **THEN** the system SHALL determine that no late-return fee is due under this rule
