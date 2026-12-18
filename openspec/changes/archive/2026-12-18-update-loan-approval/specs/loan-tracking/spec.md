## MODIFIED Requirements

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
