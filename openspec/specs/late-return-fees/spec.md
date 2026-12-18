# late-return-fees Specification

## Purpose

Charges the borrowing institution a late fee of one hundred euros for each day a work of a loan comes back after the loan's return date, and shows those fees to the registrar's office.

## Requirements

### Requirement: Borrower is charged one hundred euros for each day of delay
When a work of a loan is recorded as back in the museum after the loan's return date, the system SHALL charge the borrowing institution a late fee of one hundred euros for each day of delay of that work. The days of delay SHALL be counted from the loan's return date to the day the work is recorded as back. A loan whose works come back late SHALL be charged the sum of the late fees of its late works.

#### Scenario: Works come back one day late
- **GIVEN** an approved loan to the City Art Museum that returns on 1 September
- **WHEN** its works are recorded as back in the museum on 2 September
- **THEN** the City Art Museum is charged a late fee of 100 euros for 1 day of delay

#### Scenario: Works come back ten days late
- **GIVEN** an approved loan to the City Art Museum that returns on 1 September
- **WHEN** its works are recorded as back in the museum on 11 September
- **THEN** the City Art Museum is charged a late fee of 1,000 euros for 10 days of delay

#### Scenario: Loan of several works comes back late
- **GIVEN** an approved loan to the City Art Museum of works 2024.017, 2024.018 and 2024.019 that returns on 1 September
- **WHEN** the three works are recorded as back in the museum on 3 September
- **THEN** the City Art Museum is charged a late fee of 200 euros for each of the three works, 600 euros in all

#### Scenario: Works of a loan come back on different days
- **GIVEN** an approved loan of works 2024.017 and 2024.018 that returns on 1 September
- **AND** work 2024.017 was recorded as back on 1 September
- **WHEN** work 2024.018 is recorded as back on 4 September
- **THEN** the borrower is charged a late fee of 300 euros for work 2024.018, 3 days late
- **AND** no late fee for work 2024.017

### Requirement: No late fee when the works come back on time
The system SHALL NOT charge a late fee for a loan whose works are all recorded as back in the museum on or before the loan's return date.

#### Scenario: Works come back on the return date
- **GIVEN** an approved loan to the City Art Museum that returns on 1 September
- **WHEN** its works are recorded as back in the museum on 1 September
- **THEN** the City Art Museum is not charged a late fee for that loan

#### Scenario: Works come back before the return date
- **GIVEN** an approved loan to the City Art Museum that returns on 1 September
- **WHEN** its works are recorded as back in the museum on 25 August
- **THEN** the City Art Museum is not charged a late fee for that loan

### Requirement: Late fee follows the loan's current return date
The system SHALL count the days of delay from the loan's return date as it stands when the works come back, including a new return date from an approved extension. A pending or refused extension request SHALL NOT change the return date used for the late fee.

#### Scenario: Works come back within an approved extension
- **GIVEN** an approved loan that returned on 1 June
- **AND** the loan's extension until 1 August has been approved
- **WHEN** its works are recorded as back in the museum on 20 July
- **THEN** the borrower is not charged a late fee for that loan

#### Scenario: Works come back after an approved extension
- **GIVEN** an approved loan that returned on 1 June
- **AND** the loan's extension until 1 August has been approved
- **WHEN** its works are recorded as back in the museum on 6 August
- **THEN** the borrower is charged a late fee of 500 euros for 5 days of delay

#### Scenario: Extension was refused
- **GIVEN** an approved loan that returns on 1 June
- **AND** the loan's extension request until 1 August was refused
- **WHEN** its works are recorded as back in the museum on 6 June
- **THEN** the borrower is charged a late fee of 500 euros for 5 days of delay

### Requirement: Registrar's office sees the late fee of a loan
The system SHALL show the registrar's office, for each loan charged a late fee, the borrowing institution charged, the days of delay of each late work, and the amount of the late fee in euros.

#### Scenario: Registrar's office looks up a late loan
- **GIVEN** an approved loan to the City Art Museum that returned on 1 September
- **AND** its only work, 2024.017, was recorded as back in the museum on 4 September
- **WHEN** the registrar's office looks up the loan
- **THEN** it sees a late fee of 300 euros charged to the City Art Museum, for work 2024.017, 3 days late
