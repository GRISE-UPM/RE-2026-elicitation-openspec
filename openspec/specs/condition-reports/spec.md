# condition-reports Specification

## Purpose

Records the condition of each lent work before it leaves the museum and compares it with that record when the work returns. It also records the damage the borrower reports while the work is away and its restoration by the museum's conservator, payable by the borrower's insurer, and keeps a returned work off display during its rest period.

## Requirements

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

### Requirement: Conservator compares a returned work with its departure report
When a work that left the museum is recorded as back, the system SHALL show the conservator the work's departure condition report and SHALL allow the conservator to record the result of comparing the work with it. The result SHALL be either "no change" or "changes found" with a description of the changes.

#### Scenario: Returned work shows no change
- **GIVEN** a work that left the museum with a departure condition report and is recorded as back on 1 September
- **WHEN** the conservator compares the work with its departure report and records "no change"
- **THEN** the return comparison of the work for that loan is "no change"

#### Scenario: Returned work shows a change
- **GIVEN** a work that left the museum with a departure condition report and is recorded as back on 1 September
- **WHEN** the conservator records "changes found" with the description "new dent on the upper edge of the frame"
- **THEN** the return comparison of the work for that loan is "changes found" with that description

#### Scenario: Departure report is shown when comparing
- **GIVEN** a work recorded as back in the museum
- **WHEN** the conservator opens the return comparison of the work
- **THEN** the conservator sees the departure condition report recorded for the work on that loan

#### Scenario: Comparison of a work that has not come back
- **GIVEN** a work that has left the museum and is not recorded as back
- **WHEN** the conservator tries to record its return comparison
- **THEN** the comparison is not recorded
- **AND** the conservator is told that the work has not come back yet

### Requirement: Borrower reports damage within twenty-four hours
The system SHALL allow the borrowing institution to report damage that happened to a work while it was on loan, stating when the damage was discovered and describing it. The system SHALL record the date and time of the report. A damage report SHALL be recorded even when it is late. The system SHALL flag a damage report as late for the registrar's office when it is made more than twenty-four hours after the damage was discovered.

#### Scenario: Damage reported within twenty-four hours
- **GIVEN** a work on loan at the borrower
- **WHEN** the borrower reports on 5 April at 09:00 damage it discovered on 4 April at 10:00
- **THEN** the damage report is recorded for that work and loan
- **AND** it is not flagged as late

#### Scenario: Damage reported exactly twenty-four hours after discovery
- **GIVEN** a work on loan at the borrower
- **WHEN** the borrower reports on 5 April at 10:00 damage it discovered on 4 April at 10:00
- **THEN** the damage report is recorded
- **AND** it is not flagged as late

#### Scenario: Damage reported after twenty-four hours
- **GIVEN** a work on loan at the borrower
- **WHEN** the borrower reports on 5 April at 11:00 damage it discovered on 4 April at 10:00
- **THEN** the damage report is recorded
- **AND** it is flagged as late for the registrar's office
- **AND** the borrower is told that damage must be reported within twenty-four hours

### Requirement: Returned work rests forty-eight hours before going back on display
The system SHALL NOT allow a returned work to be put back on display until forty-eight hours have passed since it was recorded as back in the museum. Until then, the system SHALL show the work as resting, with the date and time its rest ends.

#### Scenario: Work is still resting
- **GIVEN** a work recorded as back in the museum on 1 September at 10:00
- **WHEN** a curator tries to put it back on display on 3 September at 09:00
- **THEN** the work is not put back on display
- **AND** the curator is told that the work is resting until 3 September at 10:00

#### Scenario: Rest period is over
- **GIVEN** a work recorded as back in the museum on 1 September at 10:00
- **WHEN** a curator puts it back on display on 3 September at 10:00
- **THEN** the work is shown as on display

#### Scenario: Resting work is looked up
- **GIVEN** a work recorded as back in the museum on 1 September at 10:00
- **WHEN** the registrar's office looks up the work on 2 September
- **THEN** the work is shown as resting until 3 September at 10:00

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
