# Spec Delta

## ADDED Requirements

### Requirement: Loan agreement signatures

The system SHALL allow the required loan agreement signatures to be recorded for the head of the registrar's office acting on behalf of the museum and the borrowing institution acting on its own behalf.

#### Scenario: Both agreement signatures are recorded

- **WHEN** registrar staff record both required signatures for a loan agreement
- **THEN** the system identifies the agreement signature requirements as satisfied

#### Scenario: Required agreement signature is missing

- **WHEN** either required signature has not been recorded
- **THEN** the system identifies the outstanding signature and does not mark the agreement as fully signed
