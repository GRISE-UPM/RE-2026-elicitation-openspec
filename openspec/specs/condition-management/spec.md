# condition-management Specification

## Purpose

Support condition reporting and comparison for loaned artworks, including damage notifications, restoration responsibility, and the rest period after return.

## Requirements

### Requirement: Pre-departure condition report
The system SHALL enable the conservator to record an artwork's condition before its departure from the museum.

#### Scenario: Conservator prepares the initial condition report
- **WHEN** the conservator prepares a condition report before an artwork's departure
- **THEN** the system SHALL store the report and associate it with the corresponding artwork and loan.

### Requirement: Borrower arrival condition report
The borrower SHALL prepare a condition report containing photographs when an artwork arrives at the borrowing institution. The system SHALL support recording this report and its photographs.

#### Scenario: Borrower prepares report upon artwork arrival
- **WHEN** the borrower prepares a condition report upon arrival of an artwork
- **THEN** the system SHALL allow the report and its photographs to be recorded and associated with the corresponding artwork and loan.

### Requirement: Return condition comparison
The system SHALL support the conservator in comparing an artwork's condition upon return with the condition report prepared before the artwork's departure from the museum.

#### Scenario: Artwork condition inspected upon return
- **WHEN** the conservator inspects a returned artwork
- **THEN** the system SHALL provide access to the pre-departure condition report and allow the conservator to record the comparison results.

### Requirement: Borrower damage notification
The borrower SHALL inform the museum of any damage within 24 hours. The system SHALL support recording damage notifications received from the borrower.

#### Scenario: Borrower reports damage
- **WHEN** the borrower informs the museum of damage to an artwork
- **THEN** the system SHALL record the notification and its date and time, associated with the corresponding artwork and loan.

### Requirement: Museum notification of return condition
When damage or a change in condition is discovered upon return, the museum SHALL inform the borrower within 24 hours. The system SHALL support tracking this notification.

#### Scenario: Damage or condition change discovered upon return
- **WHEN** the conservator discovers damage or a change in condition upon return
- **THEN** the system SHALL support recording the discovery and its date and time.

#### Scenario: Borrower informed of discovered damage
- **WHEN** the museum informs the borrower of damage or a condition change discovered upon return
- **THEN** the system SHALL record the notification and identify whether it occurred within 24 hours of discovery.

### Requirement: Borrower chooses restoration provider
The borrower SHALL choose who restores damaged artwork. The system SHALL support recording the borrower's choice.

#### Scenario: Restoration provider selected
- **WHEN** the borrower selects a restoration provider for damaged artwork
- **THEN** the system SHALL record the selected provider in the corresponding damage record.

### Requirement: Restoration payment responsibility
The borrower's insurer SHALL be responsible for paying for the restoration of insured damaged artwork. The system SHALL support recording this responsibility.

#### Scenario: Insured artwork requires restoration
- **WHEN** an insured artwork requires restoration following damage
- **THEN** the system SHALL support recording the borrower's insurer as responsible for the restoration costs.

### Requirement: Rest period after return
Returned artworks SHALL rest for at least 48 hours before being displayed again. The system SHALL support determining whether this rest period has been satisfied.

#### Scenario: Rest period not completed
- **WHEN** fewer than 48 hours have elapsed since the artwork was returned
- **THEN** the system SHALL identify the artwork as not yet satisfying the rest requirement for display.

#### Scenario: Rest period completed
- **WHEN** at least 48 hours have elapsed since the artwork was returned
- **THEN** the system SHALL identify the 48-hour rest requirement as satisfied.
