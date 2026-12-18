## ADDED Requirements

### Requirement: Registrar approval
The system SHALL require the approval of the head of the registrar's office for every loan.

#### Scenario: Loan not yet approved
- **WHEN** a loan has not been approved by the head of the registrar's office
- **THEN** the loan cannot proceed

### Requirement: Director approval for high-value works
The system SHALL require the director's approval, in addition to the head of the registrar's office's approval, for loans of works worth more than 100000 euros.

#### Scenario: Work worth 150000 euros
- **WHEN** a loan includes a work worth 150000 euros
- **THEN** the director's approval is required as well

#### Scenario: Work worth 50000 euros
- **WHEN** a loan includes a work worth 50000 euros
- **THEN** the director's approval is not required

### Requirement: Maximum loan duration
The system SHALL NOT allow a loan to last longer than six months.

#### Scenario: Seven-month loan
- **WHEN** a loan is set for seven months
- **THEN** the system does not accept that duration