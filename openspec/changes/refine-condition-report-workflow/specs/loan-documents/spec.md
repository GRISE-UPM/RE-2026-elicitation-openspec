# Spec Delta

## ADDED Requirements

### Requirement: Conservator prepares a pre-shipment condition report with photographs
The system SHALL require the conservator to prepare a condition report with photographs before the artwork is shipped.

#### Scenario: Pre-shipment report is prepared
- **WHEN** the conservator prepares the artwork's condition report before shipment
- **THEN** the system stores the report and its photographs in association with the loan

#### Scenario: Pre-shipment report is missing
- **WHEN** shipment information is recorded before a conservator-prepared condition report with photographs exists
- **THEN** the system identifies the missing pre-shipment report

### Requirement: Borrower prepares an arrival condition report with photographs
The system SHALL require the borrower to prepare a condition report with photographs when the artwork arrives.

#### Scenario: Arrival report is prepared
- **WHEN** the borrower prepares the arrival condition report
- **THEN** the system stores the report and its photographs in association with the loan

#### Scenario: Borrower report is prepared without photographs
- **WHEN** the borrower submits an arrival condition report without photographs
- **THEN** the system identifies that photographs are missing

### Requirement: Conservator compares a returned artwork with the pre-shipment report
The system SHALL support the conservator comparing the returned artwork with the pre-shipment condition report.

#### Scenario: Returned artwork is compared
- **WHEN** the artwork is returned and the conservator performs the comparison
- **THEN** the system makes the pre-shipment report and photographs available to the conservator for comparison

#### Scenario: Pre-shipment report is not available
- **WHEN** the conservator attempts to compare a returned artwork and no pre-shipment report exists
- **THEN** the system identifies that the pre-shipment report is unavailable

### Requirement: Condition reports are part of the loan agreement
The system SHALL associate condition reports with the loan agreement.

#### Scenario: Loan agreement is recorded
- **WHEN** a condition report is created for a loan
- **THEN** the system associates the report with that loan's agreement
