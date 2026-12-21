# Spec Delta

## ADDED Requirements

### Requirement: Arrival condition report

The system SHALL allow registrar staff to retain a condition report with photographs prepared by the borrower upon artwork arrival.

#### Scenario: Arrival condition report is recorded

- **WHEN** registrar staff register the condition report and photographs received from the borrower
- **THEN** the system associates the arrival condition report with the relevant artwork and loan

#### Scenario: Both condition reports are available

- **WHEN** an authorized museum user views the condition documentation for a loan with pre-departure and arrival reports
- **THEN** the system presents the reports as distinct records associated with the relevant artwork and loan

#### Scenario: Arrival report photographs are recorded

- **WHEN** photographs accompanying a borrower-prepared arrival condition report are registered
- **THEN** the system retains the photographs with the corresponding arrival condition report
