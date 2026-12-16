# Spec Delta

## Purpose

Support condition reporting and comparison for loaned artworks, including damage notifications, restoration responsibility, and the rest period after return.

## ADDED Requirements

### Requirement: Pre-departure condition report
The system SHALL enable the conservator to record an artwork's condition before departure.

#### Scenario: Conservator records condition before departure
- **WHEN** an artwork is prepared to depart
- **THEN** the conservator can record its condition before departure.

### Requirement: Return condition comparison
The system SHALL support comparing an artwork's condition upon return with its initial report.

#### Scenario: Artwork condition compared upon return
- **WHEN** an artwork is returned
- **THEN** its condition can be compared with the initial report.

### Requirement: Borrower damage notification
The borrower SHALL inform the museum of damage within 24 hours.

#### Scenario: Borrower informs museum of damage
- **WHEN** the borrower informs the museum of damage
- **THEN** the borrower does so within 24 hours.

### Requirement: Museum notification of return condition
When damage or a condition change is discovered upon return, the museum SHALL inform the borrower within 24 hours.

#### Scenario: Damage or condition change discovered upon return
- **WHEN** damage or a condition change is discovered upon return
- **THEN** the museum informs the borrower within 24 hours of the discovery.

### Requirement: Borrower chooses restoration provider
The borrower SHALL choose who restores damaged artwork.

#### Scenario: Restoration provider chosen
- **WHEN** damaged artwork requires restoration
- **THEN** the borrower chooses who restores it.

### Requirement: Borrower's insurer pays for restoration
The borrower's insurer SHALL pay for restoration of damaged artwork.

#### Scenario: Damaged artwork is restored
- **WHEN** damaged artwork is restored
- **THEN** the borrower's insurer pays for the restoration.

### Requirement: Rest period after return
Returned artworks SHALL rest for 48 hours before being displayed again. This rest requirement SHALL NOT be extended to subsequent shipments.

#### Scenario: Artwork returned and not yet rested for 48 hours
- **WHEN** fewer than 48 hours have elapsed since the artwork was returned
- **THEN** the artwork is not displayed again.

#### Scenario: Artwork has rested for 48 hours
- **WHEN** at least 48 hours have elapsed since the artwork was returned
- **THEN** the 48-hour rest requirement is satisfied.

#### Scenario: Subsequent shipment
- **WHEN** an artwork is being prepared for a subsequent shipment
- **THEN** this 48-hour rest requirement is not applied solely because of that shipment.
