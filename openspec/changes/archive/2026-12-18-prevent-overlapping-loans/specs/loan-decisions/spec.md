## ADDED Requirements

### Requirement: A work is lent once at a time
The system SHALL NOT allow the approval of a loan whose dates overlap with the dates of another approved loan of the same work.

#### Scenario: Overlapping dates
- **WHEN** the head of the registrar's office tries to approve a loan from 15 May to 15 August of a work that is approved on loan from 1 March to 1 June
- **THEN** the system refuses the approval
- **AND** shows which loan overlaps

#### Scenario: Consecutive loans
- **WHEN** the head of the registrar's office approves a loan that starts after the end of another approved loan of the same work
- **THEN** the system accepts the approval
