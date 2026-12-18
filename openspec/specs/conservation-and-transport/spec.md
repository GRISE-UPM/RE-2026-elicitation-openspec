# conservation-and-transport Specification

## Purpose

Manages conservator pre-departure and return condition reports, 24-hour damage incident reporting, borrowing gallery climate verification, approved fine-art carriers, courier assignment, and high-value climate-controlled crating.

## Requirements

### Requirement: Pre-departure and return condition reports
The system SHALL allow the conservator to record a condition report before an artwork leaves the museum and SHALL require a return condition comparison against the pre-departure report when the artwork comes back.

#### Scenario: Record pre-departure condition report
- **WHEN** the conservator creates and submits a pre-departure condition report for an approved loan
- **THEN** the system stores the timestamped report linked to the loan and artwork and enables curator read access

#### Scenario: Block dispatch without a pre-departure condition report
- **GIVEN** an approved loan has no recorded pre-departure condition report
- **WHEN** a registrar attempts to mark the artwork as dispatched
- **THEN** the system rejects dispatch and indicates that the conservator's pre-departure condition report is required

#### Scenario: Compare returning artwork against pre-departure report
- **GIVEN** an artwork with a stored pre-departure condition report has returned from a loan
- **WHEN** the conservator records the return condition inspection
- **THEN** the system displays the pre-departure report alongside the return inspection and records whether any discrepancies were observed

### Requirement: 24-hour damage incident reporting
The system SHALL record damage reports submitted by borrowers, track whether damage was reported within 24 hours of occurrence or discovery, and notify the conservator and registrar's office immediately.

#### Scenario: Log timely damage report within 24 hours
- **WHEN** a damage incident is recorded with a report timestamp within 24 hours of the incident timestamp
- **THEN** the system logs the incident as compliant with the 24-hour reporting rule and alerts the conservator and registrar's office

#### Scenario: Flag late damage report exceeding 24 hours
- **WHEN** a damage incident is recorded more than 24 hours after the incident timestamp
- **THEN** the system logs the incident, flags a breach of the 24-hour reporting deadline, and alerts the conservator and registrar's office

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

### Requirement: Approved fine-art carrier selection
The system SHALL maintain a list of approved fine-art carriers and MUST restrict loan shipping assignments to carriers on that approved list.

#### Scenario: Assign an approved fine-art carrier
- **WHEN** a registrar assigns a shipping company from the museum's approved fine-art carriers list to a loan
- **THEN** the system stores the carrier assignment on the loan transport record

#### Scenario: Reject an unapproved carrier
- **WHEN** a user attempts to assign a shipping company that is not on the approved fine-art carriers list
- **THEN** the system rejects the assignment and displays an error stating that only approved fine-art carriers may be used

### Requirement: High-value custom climate-controlled crating
The system SHALL require custom crates with climate control exclusively for artworks valued strictly above €200,000, and SHALL NOT mandate custom climate-controlled crates for artworks valued at €200,000 or less.

#### Scenario: Require custom climate-controlled crate above 200,000 euros
- **WHEN** a loaned artwork has an insured value strictly greater than €200,000
- **THEN** the system marks custom climate-controlled crating as mandatory before dispatch

#### Scenario: Block dispatch of high-value artwork without climate-controlled crating
- **GIVEN** a loaned artwork has an insured value strictly greater than €200,000 and custom climate-controlled crating is not confirmed
- **WHEN** a registrar attempts to mark the artwork as dispatched
- **THEN** the system blocks dispatch and states that a custom climate-controlled crate is required

#### Scenario: Standard crating permitted at or below 200,000 euros
- **WHEN** a loaned artwork has an insured value of €200,000 or less
- **THEN** the system does not require a custom climate-controlled crate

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
