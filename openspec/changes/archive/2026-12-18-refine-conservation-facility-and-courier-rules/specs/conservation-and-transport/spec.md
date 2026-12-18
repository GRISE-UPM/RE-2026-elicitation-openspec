# Spec Delta

## ADDED Requirements

### Requirement: Borrower arrival condition report with photographs
The system SHALL record the arrival condition report written by the borrowing institution upon receiving an artwork, MUST require photographic attachments on that report, and SHALL display it alongside the conservator's pre-departure and return condition reports.

#### Scenario: Record borrower arrival condition report with photographs
- **GIVEN** a dispatched artwork has arrived at the borrowing institution
- **WHEN** a registrar or conservator records the borrower's arrival condition report with at least one photograph attached
- **THEN** the system stores the timestamped arrival report linked to the loan and makes it viewable alongside the pre-departure report

#### Scenario: Reject arrival condition report without photographs
- **WHEN** a user attempts to submit a borrower arrival condition report without attaching any photographs
- **THEN** the system rejects the submission and states that photographs are required on arrival condition reports

#### Scenario: View arrival condition report alongside pre-departure and return reports
- **GIVEN** a loan has a stored pre-departure report and a stored borrower arrival condition report with photographs
- **WHEN** the conservator or a curator opens the loan's condition history
- **THEN** the system displays the pre-departure report, the borrower arrival report with its photographs, and any return inspection in chronological order

## MODIFIED Requirements

### Requirement: Borrowing gallery climate verification
The system SHALL require a facility report from the borrowing institution before lending demonstrating both room climate control (temperature and humidity within required ranges) and room security, and MUST verify compliance before dispatch.

#### Scenario: Approve compliant gallery conditions
- **WHEN** a submitted facility report shows borrowing gallery temperature and humidity within required ranges and confirms all items on the museum's room security checklist
- **THEN** the system marks gallery facility verification as passed

#### Scenario: Block lending for out-of-range gallery conditions
- **WHEN** a facility report shows borrowing gallery temperature or humidity outside the required museum ranges or fails any item on the museum's room security checklist
- **THEN** the system marks gallery facility verification as failed and prevents marking the loan ready for dispatch

#### Scenario: Block lending without a facility report
- **GIVEN** no facility report has been submitted by the borrowing institution
- **WHEN** a registrar attempts to mark the loan ready for dispatch
- **THEN** the system blocks dispatch and states that a facility report covering climate control and security is required

### Requirement: Courier assignment for crate transport
The system SHALL require assigning a museum courier to accompany the artwork during transport for every loan valued strictly above €100,000, and SHALL NOT require a museum courier for artworks valued at €100,000 or less.

#### Scenario: Assign a courier to a loan shipment
- **GIVEN** a loaned artwork has an insured value strictly greater than €100,000
- **WHEN** a registrar assigns an available museum courier to the loan shipment
- **THEN** the system records the courier on the transport plan and marks courier assignment as complete

#### Scenario: Block dispatch without an assigned courier
- **GIVEN** a loaned artwork has an insured value strictly greater than €100,000 and has no assigned courier
- **WHEN** a registrar attempts to mark the shipment as dispatched
- **THEN** the system blocks dispatch and indicates that a museum courier is required for works valued above €100,000

#### Scenario: Permit dispatch without a courier at or below 100,000 euros
- **GIVEN** a loaned artwork has an insured value of €100,000 or less
- **WHEN** a registrar prepares the shipment without assigning a museum courier
- **THEN** the system allows dispatch to proceed without courier assignment
