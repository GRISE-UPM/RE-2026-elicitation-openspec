# loan-history Specification

## Purpose

Keeps a dated history of each loan, from request to return, including its shipment, and shows at any moment whether each work is in the museum or on loan and with which borrower.

## Requirements

### Requirement: History of each loan
The system SHALL keep for each loan the dates of its request, approval, insurance, loan agreement, condition report, shipment and return.

#### Scenario: Event recorded
- **WHEN** one of those events happens for a loan
- **THEN** the system adds the event and its date to the history of that loan

#### Scenario: View the history
- **WHEN** a user opens the history of a loan
- **THEN** the system lists the events in date order

### Requirement: Shipment record
The system SHALL record the shipping company, the shipment date and the delivery date of each loan.

#### Scenario: Delivery confirmed
- **WHEN** a registrar's office user records the delivery date confirmed by the shipping company
- **THEN** the system stores it in the history of the loan

### Requirement: Location of every work
The system SHALL show for each work whether it is in the museum or on loan, and in the second case to which borrower.

#### Scenario: Work on loan
- **WHEN** a user looks up a work that has been shipped and not yet returned
- **THEN** the system shows it as on loan
- **AND** shows the borrower and the expected return date

#### Scenario: Work back in the museum
- **WHEN** the return of a work is recorded
- **THEN** the system shows the work as in the museum
