# Spec Delta

## ADDED Requirements

### Requirement: Mandatory exhibition and catalogue credit
The system SHALL record the borrower's obligation to credit the lending museum in both the exhibition and its catalogue for every approved loan.

#### Scenario: Confirm exhibition and catalogue credit obligation
- **GIVEN** a loan is being prepared for dispatch
- **WHEN** the registrar records confirmation of the museum's required credit wording for both the exhibition and the catalogue
- **THEN** the system marks the credit obligation as confirmed on the loan record

#### Scenario: Block dispatch without confirmed museum credit
- **GIVEN** an approved loan does not have confirmed credit wording for both the exhibition and the catalogue (including when only one of the two is confirmed)
- **WHEN** a registrar attempts to mark the artwork as dispatched
- **THEN** the system blocks dispatch and identifies which credit confirmation (exhibition, catalogue, or both) is missing

### Requirement: Photography permission tracking
The system SHALL record explicit photography permission status for each loaned artwork and SHALL default photography to not permitted until explicit permission is logged.

#### Scenario: Record explicit photography permission
- **WHEN** a registrar logs explicit photography permission for a loan including the granting party, timestamp, and any usage scope
- **THEN** the system marks photography as permitted for that loan and records the authorization in loan history

#### Scenario: Photography defaults to not permitted
- **WHEN** a new loan request is created without recorded photography permission
- **THEN** the system sets photography permission status to not permitted

#### Scenario: Revoke previously granted photography permission
- **GIVEN** photography permission was previously logged as permitted for a loan
- **WHEN** a registrar records a revocation of photography permission with a reason
- **THEN** the system updates the status to not permitted and records the revocation in loan history
