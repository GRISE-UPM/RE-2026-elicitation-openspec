# Spec Delta

## ADDED Requirements

### Requirement: Head of registrar approves every loan
Every loan SHALL be approved by the head of the registrar's office.

#### Scenario: Loan approval is assigned to the head
- **WHEN** a loan is approved
- **THEN** the approval is given by the head of the registrar's office

### Requirement: Maximum loan duration
A loan SHALL last six months at most.

#### Scenario: Loan duration is within the limit
- **WHEN** a loan is established with a duration of six months or less
- **THEN** the duration satisfies the maximum loan duration

#### Scenario: Loan duration exceeds the limit
- **WHEN** a proposed loan duration exceeds six months
- **THEN** the duration does not satisfy the maximum loan duration
