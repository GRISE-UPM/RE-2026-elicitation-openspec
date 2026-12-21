# Spec Delta

## MODIFIED Requirements

### Requirement: Borrower damage report
The system SHALL allow registrar staff to record damage reports received from borrowers, who must notify the museum of artwork damage within 24 hours.

#### Scenario: Damage report is received
- **WHEN** registrar staff register a damage report received from a borrower
- **THEN** the system associates the report and its receipt time with the relevant artwork and loan

#### Scenario: Damage report is received within 24 hours
- **WHEN** a damage report is received within 24 hours of the borrower discovering the damage
- **THEN** the system records the report as timely

#### Scenario: Damage report is received after 24 hours
- **WHEN** a damage report is received more than 24 hours after the borrower discovered the damage
- **THEN** the system records the report as late

### Requirement: Return condition comparison
The system SHALL allow the conservator to record a comparison between the returned artwork's condition and its pre-departure condition report.

#### Scenario: Returned condition matches
- **WHEN** the conservator records that the artwork's condition matches the pre-departure report
- **THEN** the system retains the assessment result

#### Scenario: Returned condition differs
- **WHEN** the conservator identifies differences from the pre-departure report
- **THEN** the system retains the identified differences for follow-up

## ADDED Requirements

### Requirement: Late artwork return fee
The system SHALL calculate a late-return fee of EUR 100 per day for an artwork returned after the agreed return date.

#### Scenario: Artwork remains overdue
- **WHEN** an artwork is returned one or more days after the agreed return date
- **THEN** the system records EUR 100 per overdue day as the late-return fee

#### Scenario: Retrospective extension affects overdue status
- **WHEN** a late return has a retrospective or otherwise unresolved extension decision
- **THEN** the system preserves the extension conflict and does not invent when late-fee calculation begins or ends

### Requirement: Borrower handling fee responsibility
The system SHALL record that the borrower pays the museum's handling fee.

#### Scenario: Handling fee is associated with a loan
- **WHEN** a museum handling fee is required for a loan
- **THEN** the system associates the fee responsibility with the borrower

#### Scenario: Handling fee amount is unresolved
- **WHEN** staff attempt to calculate or finalize the handling fee
- **THEN** the system leaves the unspecified amount and calculation unresolved rather than inventing a fee

### Requirement: Lost artwork replacement
The system SHALL require the borrower to provide an equivalent artwork if a borrowed artwork is lost.

#### Scenario: Lost artwork requires replacement
- **WHEN** a borrowed artwork is recorded as lost
- **THEN** the system identifies the requirement for the borrower to provide an equivalent artwork

#### Scenario: Equivalence criteria are unresolved
- **WHEN** staff evaluate whether a replacement artwork is equivalent
- **THEN** the system records the decision as unresolved rather than inventing acceptance criteria

### Requirement: Damaged artwork restoration
The system SHALL allow the borrower to select the restoration provider and SHALL associate restoration payment responsibility with the borrower's insurer.

#### Scenario: Restoration provider is selected
- **WHEN** the borrower selects a restoration provider for a damaged artwork
- **THEN** the system retains the provider selection

#### Scenario: Borrower's insurer covers restoration
- **WHEN** insured restoration work is confirmed
- **THEN** the system records that the borrower's insurer pays for restoration

#### Scenario: Restoration insurance status is unresolved
- **WHEN** restoration cost responsibility is unclear or the artwork is uninsured
- **THEN** the system records the unresolved cost responsibility without inventing a payer
