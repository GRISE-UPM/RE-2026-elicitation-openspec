## MODIFIED Requirements

### Requirement: Conservator records a condition report before a work leaves
The system SHALL allow the conservator to record a departure condition report for each work of a loan whose request has the status "approved". The report SHALL describe the work's condition and SHALL include photographs of the work. The system SHALL NOT record a departure condition report without photographs. The system SHALL NOT record a work of a loan as having left the museum until a departure condition report for that work on that loan has been recorded.

#### Scenario: Departure report is recorded for a work of an approved loan
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the conservator records a departure condition report for that work describing a small scratch on the lower left of the frame, with photographs of the work
- **THEN** the departure condition report of work 2024.017 for that loan is on file with its photographs

#### Scenario: Departure report without photographs
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the conservator records a departure condition report for that work describing its condition, without any photograph
- **THEN** the report is not recorded
- **AND** the conservator is told that a condition report must include photographs of the work

#### Scenario: Work leaves with its departure report on file
- **GIVEN** a work of an approved loan with a departure condition report on file
- **WHEN** the registrar's office records that the work has left the museum on 1 March
- **THEN** the work is recorded as having left the museum on 1 March

#### Scenario: Work without a departure report cannot leave
- **GIVEN** a work of an approved loan without a departure condition report
- **WHEN** the registrar's office tries to record that the work has left the museum
- **THEN** the departure is not recorded
- **AND** the registrar's office is told that the conservator must record a condition report before the work leaves

#### Scenario: Departure report for a work of a pending loan request
- **GIVEN** a loan request with the status "pending"
- **WHEN** the conservator tries to record a departure condition report for one of its works
- **THEN** the report is not recorded
- **AND** the conservator is told that condition reports are recorded only for the works of an approved loan

## ADDED Requirements

### Requirement: Museum's conservator restores a damaged lent work
The system SHALL allow the museum's conservator to record the restoration of a work of a loan when that work is damaged on that loan: the borrower has reported damage to it, or the return comparison of the work found changes. The system SHALL record a restoration only from the museum's conservator. The system SHALL NOT record a restoration for a work of a loan that is not damaged on that loan.

#### Scenario: Conservator restores a work after a damage report
- **GIVEN** work 2024.017 of an approved loan for which the borrower has reported damage
- **WHEN** the museum's conservator records the restoration of the work, describing the work done
- **THEN** the restoration of work 2024.017 for that loan is on file

#### Scenario: Conservator restores a work after changes found on return
- **GIVEN** work 2024.017 whose return comparison for a loan is "changes found" with the description "new dent on the upper edge of the frame"
- **WHEN** the museum's conservator records the restoration of the work
- **THEN** the restoration of work 2024.017 for that loan is on file

#### Scenario: Borrower tries to record a restoration
- **GIVEN** work 2024.017 of an approved loan for which the borrower has reported damage
- **WHEN** the borrower tries to record a restoration of the work done by a restorer it chose
- **THEN** the restoration is not recorded
- **AND** the borrower is told that a damaged lent work is restored by the museum's conservator

#### Scenario: Restoration of a work that is not damaged
- **GIVEN** work 2024.017 whose return comparison for a loan is "no change"
- **AND** no damage has been reported for it on that loan
- **WHEN** the museum's conservator tries to record a restoration of the work for that loan
- **THEN** the restoration is not recorded
- **AND** the conservator is told that only a work damaged on the loan is restored for it

### Requirement: Borrower's insurer pays for the restoration
The system SHALL record the cost in euros of each restoration of a lent work. The system SHALL show the cost of the restoration as payable by the insurer of the borrowing institution of that loan.

#### Scenario: Restoration cost is payable by the borrower's insurer
- **GIVEN** work 2024.017 lent to the City Art Gallery and damaged on that loan
- **WHEN** the museum's conservator records its restoration with a cost of 3,200 euros
- **THEN** the restoration is shown with a cost of 3,200 euros payable by the City Art Gallery's insurer

#### Scenario: Registrar's office looks up the restorations of a loan
- **GIVEN** a loan to the City Art Gallery with one restoration of 3,200 euros recorded for work 2024.017
- **WHEN** the registrar's office looks up the loan
- **THEN** it sees the restoration of work 2024.017 with its cost of 3,200 euros payable by the City Art Gallery's insurer
