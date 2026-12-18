# loan-request-management Specification

## Purpose

The museum can register and review loan requests received from other museums and foundations.

## Requirements

### Requirement: Eligible borrowers
The system SHALL accept loan requests only from museums, foundations and public institutions.

#### Scenario: Eligible institution
- **WHEN** a foundation submits a loan request
- **THEN** the request is accepted for review

#### Scenario: Private individual
- **WHEN** a private individual submits a loan request
- **THEN** the request is rejected because the borrower is not a museum, foundation or public institution

### Requirement: Lendable artwork types
The system SHALL allow loans only of paintings, sculptures, drawings and installations.

#### Scenario: Work of another type
- **WHEN** a request includes a work that is not a painting, sculpture, drawing or installation
- **THEN** the request for that work is rejected

### Requirement: Request lead time
The system SHALL require a loan request to be received at least 30 days before the opening.

#### Scenario: Request received too late
- **WHEN** a request is received 20 days before the opening
- **THEN** the system indicates that the request does not meet the 30-day lead time

### Requirement: Register incoming loan requests
The museum SHALL be able to register a loan request received from another museum or foundation.

#### Scenario: Register a museum loan request
- **WHEN** a loan request is received from another museum
- **THEN** the museum can register it in the loan request process

#### Scenario: Register a foundation loan request
- **WHEN** a loan request is received from a foundation
- **THEN** the museum can register it in the loan request process

### Requirement: Review registered loan requests
The museum SHALL be able to review a loan request after it has been registered.

#### Scenario: Review an available registered request
- **WHEN** museum staff select a registered loan request
- **THEN** the staff can review the request

### Requirement: Head of registrar approves every loan
Every loan SHALL be approved by the head of the registrar's office.

#### Scenario: Loan approval is assigned to the head
- **WHEN** a loan is approved
- **THEN** the approval is given by the head of the registrar's office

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
A loan SHALL last six months at most.

#### Scenario: Loan duration is within the limit
- **WHEN** a loan is established with a duration of six months or less
- **THEN** the duration satisfies the maximum loan duration

#### Scenario: Loan duration exceeds the limit
- **WHEN** a proposed loan duration exceeds six months
- **THEN** the duration does not satisfy the maximum loan duration

#### Scenario: Seven-month loan
- **WHEN** a loan is set for seven months
- **THEN** the system does not accept that duration

### Requirement: Arrange approved loan insurance
The museum SHALL manage arranging insurance for an approved artwork loan.

#### Scenario: Insurance is arranged for an approved loan
- **WHEN** an artwork loan has been approved
- **THEN** the museum can arrange insurance for the loan

### Requirement: Insurance exemption for low-value works
The system SHALL allow a loan of a work worth less than 10000 euros to proceed without insurance.

#### Scenario: Work worth 8000 euros
- **WHEN** a loan includes a work worth 8000 euros
- **THEN** the loan may proceed without insurance

#### Scenario: Work worth 20000 euros
- **WHEN** a loan includes a work worth 20000 euros
- **THEN** the loan requires insurance

### Requirement: Insurance coverage period
The system SHALL record that insurance cover runs from the moment the work leaves the museum gallery until it is back on its wall.

#### Scenario: Work in transit
- **WHEN** a work is being shipped to or from the borrower
- **THEN** it is covered by the insurance

### Requirement: Prepare the loan agreement
The museum SHALL prepare a loan agreement for an approved artwork loan.

#### Scenario: Loan agreement preparation begins
- **WHEN** an approved artwork loan enters preparation
- **THEN** the museum can prepare the loan agreement

### Requirement: Conduct the artwork condition report
The museum SHALL conduct a condition report for an artwork loan.

#### Scenario: Artwork condition is reported
- **WHEN** preparation of an artwork loan requires documentation of the artwork's condition
- **THEN** the museum can conduct a condition report

### Requirement: Carrier selection
The museum SHALL choose the carrier for a loan from its approved list of fine-art carriers.

#### Scenario: Carrier on the approved list
- **WHEN** the registrar assigns a carrier that is on the approved list
- **THEN** the system accepts the assignment

#### Scenario: Carrier not on the approved list
- **WHEN** the registrar assigns a carrier that is not on the approved list
- **THEN** the system does not accept the assignment

### Requirement: Climate-controlled crates for high-value works
The system SHALL require custom crates with climate control for works worth more than 200000 euros.

#### Scenario: Work worth 250000 euros
- **WHEN** a loan includes a work worth 250000 euros
- **THEN** the shipment requires a custom crate with climate control

#### Scenario: Work worth 150000 euros
- **WHEN** a loan includes a work worth 150000 euros
- **THEN** a custom crate with climate control is not required

### Requirement: Condition check on return
The system SHALL require the conservator to compare each returned work with the condition report made before it left.

#### Scenario: Work returned
- **WHEN** a work comes back from a loan
- **THEN** the conservator compares its condition with the report made before it left

### Requirement: Damage reporting
The system SHALL require the borrower to report any damage to the museum within 24 hours.

#### Scenario: Damage reported in time
- **WHEN** the borrower reports damage 10 hours after it is found
- **THEN** the report meets the 24-hour rule

### Requirement: Damage restoration
The system SHALL record that damage is restored by whoever the borrower chooses and that the borrower's insurer pays for it.

#### Scenario: Damaged work
- **WHEN** a work is returned damaged
- **THEN** the restorer is chosen by the borrower and the cost is paid by the borrower's insurer

### Requirement: Lost works
The system SHALL record that, when a work is lost, the borrower hands the museum an equivalent work.

#### Scenario: Work lost
- **WHEN** a work is lost during a loan
- **THEN** the borrower must hand over an equivalent work

### Requirement: Late return fee
The system SHALL charge the borrower 100 euros for each day a work is returned after the agreed date.

#### Scenario: Work returned five days late
- **WHEN** a work is returned five days after the agreed date
- **THEN** the borrower is charged 500 euros
