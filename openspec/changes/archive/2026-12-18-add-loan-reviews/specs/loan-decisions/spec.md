## ADDED Requirements

### Requirement: Curators review the loan period and return date
The system SHALL allow curators to see the loan agreement and the condition report of a loan under review, and to record whether they agree with the loan period and the return date.

#### Scenario: Curator agrees
- **WHEN** a curator records agreement with the loan period and return date
- **THEN** the system stores the curator's name, the answer and the date with the loan

#### Scenario: Curator disagrees
- **WHEN** a curator records disagreement with the loan period or the return date
- **THEN** the system stores the answer and the date with the loan
- **AND** shows it to the head of the registrar's office when she decides

### Requirement: Conservator checks that the work can travel
The system SHALL allow the conservator to record whether a work is fit to travel.

#### Scenario: Fit to travel
- **WHEN** the conservator records that a work is fit to travel
- **THEN** the system stores the result and the date with the loan

#### Scenario: Not fit to travel
- **WHEN** the conservator records that a work is not fit to travel
- **THEN** the system stores the result and the date with the loan
- **AND** shows it to the head of the registrar's office when she decides
