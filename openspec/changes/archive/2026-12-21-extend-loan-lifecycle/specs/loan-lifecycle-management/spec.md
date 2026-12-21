# Spec Delta

## ADDED Requirements

### Requirement: Late artwork return fee

The system SHALL calculate a late-return fee of EUR 100 for each confirmed overdue day.

#### Scenario: Artwork is returned on time

- **WHEN** an artwork is returned without any overdue days
- **THEN** the system records a late-return fee of EUR 0

#### Scenario: Artwork is returned one day late

- **WHEN** an artwork is returned with one confirmed overdue day
- **THEN** the system calculates a late-return fee of EUR 100

#### Scenario: Artwork is returned multiple days late

- **WHEN** an artwork is returned with five confirmed overdue days
- **THEN** the system calculates a late-return fee of EUR 500

### Requirement: Borrower handling fee responsibility

The system SHALL record the borrowing institution as responsible for paying the museum's handling fee.

#### Scenario: Handling fee is associated with a loan

- **WHEN** registrar staff record a handling fee for an artwork loan
- **THEN** the system identifies the borrowing institution as responsible for paying that fee

### Requirement: Lost artwork replacement

The system SHALL identify an equivalent replacement artwork as a borrower obligation when a borrowed artwork is lost.

#### Scenario: Borrowed artwork is recorded as lost

- **WHEN** registrar staff record that a borrowed artwork has been lost
- **THEN** the system records the borrower's obligation to provide an equivalent replacement artwork

### Requirement: Restoration provider selection

The system SHALL allow registrar staff to record the restoration provider selected by the borrower for damaged artwork.

#### Scenario: Borrower selects a restoration provider

- **WHEN** registrar staff register the restoration provider selected by the borrower
- **THEN** the system associates the selected provider with the corresponding artwork damage incident

### Requirement: Insured restoration cost responsibility

The system SHALL record the borrower's insurer as responsible for restoration costs covered by the borrower's insurance.

#### Scenario: Restoration is covered by insurance

- **WHEN** registrar staff record restoration costs covered by the borrower's insurance
- **THEN** the system associates the insured restoration costs with the borrower's insurer
