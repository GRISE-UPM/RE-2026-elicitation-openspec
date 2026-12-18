# loan-tracking Specification

## Purpose

Shows museum staff where each work of the collection is and whether it is available, lets borrowing institutions follow the status of their own loans, and reminds the registrar's office thirty days before each return date.

## Requirements

### Requirement: Museum staff see where each work is
The system SHALL allow museum staff to look up a work by its inventory (barcode) number and see where it is: "in the museum" when it has not left or is back, "in transit to the borrower" between leaving and arrival at the borrower, and "at the borrower" between that arrival and being back. A work away SHALL be shown with the borrowing institution and the loan's return date.

#### Scenario: Work that has never left
- **GIVEN** the work with inventory number 2024.017, which is not part of any approved loan
- **WHEN** a curator looks up work 2024.017
- **THEN** the work is shown as in the museum

#### Scenario: Work travelling to the borrower
- **GIVEN** work 2024.017 of an approved loan to the City Art Museum, recorded as having left the museum on 1 March
- **AND** its arrival at the borrower has not been recorded
- **WHEN** the registrar's office looks up work 2024.017 on 2 March
- **THEN** the work is shown as in transit to the borrower, the City Art Museum

#### Scenario: Work at the borrower
- **GIVEN** work 2024.017 of an approved loan to the City Art Museum that returns on 1 September
- **AND** the work left the museum on 1 March and arrived at the borrower on 3 March
- **WHEN** a curator looks up work 2024.017 on 10 April
- **THEN** the work is shown as at the borrower, the City Art Museum
- **AND** the return date shown is 1 September

#### Scenario: Work back in the museum
- **GIVEN** work 2024.017 that left the museum on 1 March for an approved loan and was recorded as back on 1 September
- **WHEN** a curator looks up work 2024.017 on 5 September
- **THEN** the work is shown as in the museum

#### Scenario: Return date follows an approved extension
- **GIVEN** work 2024.017 at the borrower for an approved loan that returned on 1 June
- **AND** the loan's extension until 1 August has been approved
- **WHEN** the registrar's office looks up work 2024.017
- **THEN** the return date shown is 1 August

### Requirement: Museum staff see whether a work is available
The system SHALL show museum staff whether a work of the collection is available. A work SHALL be shown as "on loan" from the time it is recorded as having left the museum until it is recorded as back. A work SHALL be shown as "available" at all other times.

#### Scenario: Work not out of the museum is available
- **GIVEN** the work with inventory number 2024.017, which has not left the museum
- **WHEN** a curator checks whether work 2024.017 is available
- **THEN** the work is shown as available

#### Scenario: Work out of the museum is on loan
- **GIVEN** work 2024.017 recorded as having left the museum on 1 March and not recorded as back
- **WHEN** a curator checks whether work 2024.017 is available
- **THEN** the work is shown as on loan

#### Scenario: Work that has come back is available again
- **GIVEN** work 2024.017 that left the museum on 1 March and was recorded as back on 1 September
- **WHEN** a curator checks whether work 2024.017 is available on 5 September
- **THEN** the work is shown as available

### Requirement: Borrower follows the status of its loans
The system SHALL allow a borrowing institution to see each of its loan requests with its status ("pending", "approved" or "refused"), and the return date of the loan. A borrowing institution SHALL see only its own loan requests.

#### Scenario: Borrower sees its loans and their status
- **GIVEN** the City Art Museum has a pending loan request returning on 1 June and an approved loan returning on 1 September
- **WHEN** the City Art Museum looks at its loans
- **THEN** it sees the request returning on 1 June with the status "pending"
- **AND** it sees the loan returning on 1 September with the status "approved"

#### Scenario: Borrower sees a refused request
- **GIVEN** the City Art Museum has a loan request that the loans committee refused
- **WHEN** the City Art Museum looks at its loans
- **THEN** it sees that request with the status "refused"

#### Scenario: Borrower sees the extended return date
- **GIVEN** the City Art Museum has an approved loan that returned on 1 June
- **AND** the loan's extension until 1 August has been approved
- **WHEN** the City Art Museum looks at its loans
- **THEN** it sees the loan with the return date 1 August

#### Scenario: Borrower does not see other borrowers' loans
- **GIVEN** the Harbour Foundation has an approved loan
- **WHEN** the City Art Museum looks at its loans
- **THEN** the Harbour Foundation's loan is not among them

### Requirement: Registrar's office is reminded thirty days before each return date
The system SHALL remind the registrar's office of each approved loan on the day that falls thirty days before the loan's return date. The reminder SHALL name the borrowing institution and the return date. The system SHALL NOT give this reminder for a loan request that is pending or refused. When an approved extension changes the return date of a loan, the reminder SHALL be given thirty days before the new return date.

#### Scenario: Reminder thirty days before the return date
- **GIVEN** an approved loan to the City Art Museum that returns on 1 September
- **WHEN** it is 2 August
- **THEN** the registrar's office is reminded that the loan to the City Art Museum returns on 1 September

#### Scenario: No reminder earlier than thirty days before
- **GIVEN** an approved loan to the City Art Museum that returns on 1 September
- **WHEN** it is 1 August
- **THEN** the registrar's office has not been reminded of that loan's return

#### Scenario: No reminder for a pending loan request
- **GIVEN** a loan request with the status "pending" that returns on 1 September
- **WHEN** it is 2 August
- **THEN** the registrar's office is not reminded of that request

#### Scenario: Reminder follows an approved extension
- **GIVEN** an approved loan that returned on 1 June
- **AND** the loan's extension until 1 August was approved on 10 April
- **WHEN** it is 2 May
- **THEN** the registrar's office is not reminded of a return on 1 June
- **AND** when it is 2 July, the registrar's office is reminded that the loan returns on 1 August
