# Spec Delta

## Purpose

Manages conservator pre-departure and return condition reports, 24-hour damage incident reporting, borrowing gallery climate verification, approved fine-art carriers, courier assignment, and high-value climate-controlled crating.

## ADDED Requirements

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
The system SHALL record the borrowing museum's gallery temperature and humidity measurements before lending and MUST verify that both fall within the museum's required environmental ranges.

#### Scenario: Approve compliant gallery conditions
- **WHEN** recorded temperature and humidity values for the borrowing gallery fall within the required museum ranges
- **THEN** the system marks gallery environmental verification as passed

#### Scenario: Block lending for out-of-range gallery conditions
- **WHEN** recorded temperature or humidity for the borrowing gallery falls outside the required museum ranges
- **THEN** the system marks gallery environmental verification as failed and prevents marking the loan ready for dispatch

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
The system SHALL require assigning a museum courier to accompany crates during artwork transport for every dispatched loan.

#### Scenario: Assign a courier to a loan shipment
- **WHEN** a registrar assigns an available museum courier to a loan shipment
- **THEN** the system records the courier on the transport plan and marks courier assignment as complete

#### Scenario: Block dispatch without an assigned courier
- **GIVEN** a loan shipment has no assigned courier
- **WHEN** a registrar attempts to mark the shipment as dispatched
- **THEN** the system blocks dispatch and indicates that a courier must be assigned
