# Spec Delta

## MODIFIED Requirements

### Requirement: Conservator condition review
The system SHALL require a conservator's review of the artwork's condition before the artwork is released for lending.

#### Scenario: Condition report is reviewed
- **WHEN** the conservator reviews the pre-departure condition report
- **THEN** the system records the review outcome

#### Scenario: Condition review is missing
- **WHEN** staff attempt to complete loan preparation without a recorded conservator review
- **THEN** the system identifies the missing review and prevents preparation completion

### Requirement: Condition report retention
The system SHALL retain the pre-departure artwork condition report with the associated loan record.

#### Scenario: Prepared loan documentation is viewed
- **WHEN** an authorized museum user opens the loan documentation
- **THEN** the system provides access to the associated pre-departure condition report

## ADDED Requirements

### Requirement: Arrival condition report
The system SHALL distinguish a borrower-prepared arrival condition report with photographs from the museum's pre-departure condition report.

#### Scenario: Borrower submits arrival report
- **WHEN** the artwork arrives and the borrower prepares a condition report with photographs
- **THEN** the system stores the report as a separate arrival condition record

#### Scenario: Pre-departure report is available
- **WHEN** the arrival report is recorded
- **THEN** the system retains links to both the arrival report and the separate pre-departure condition report

#### Scenario: Arrival report responsibility is unresolved
- **WHEN** the museum or borrower responsibility for completing or validating the arrival report is unclear
- **THEN** the system records the responsibility question without inventing a rule
