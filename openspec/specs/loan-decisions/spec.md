# loan-decisions Specification

## Purpose

Makes the head of the registrar's office decide on every loan request after seeing the curators' agreement and the conservator's fitness-to-travel check, never approving two overlapping loans of the same work, and keeps each decision visible with its date and, for a rejection, its reason.

## Requirements

### Requirement: Head of the registrar's office approves every loan
The system SHALL require the approval of the head of the registrar's office before a loan can go ahead.

#### Scenario: Head approves
- **WHEN** the head of the registrar's office approves a request under review
- **THEN** the system marks the request as an approved loan
- **AND** records the approval date

#### Scenario: Someone else tries to approve
- **WHEN** a user who is not the head of the registrar's office tries to approve a request
- **THEN** the system refuses the action

### Requirement: Rejections state a reason
The system SHALL record a reason whenever a request is rejected, whether by the system or by the head of the registrar's office.

#### Scenario: Head rejects a request
- **WHEN** the head of the registrar's office rejects a request
- **THEN** the system requires a reason before saving the rejection
- **AND** the reason is one of: insufficient information, required conditions not met, work not eligible, borrower not eligible, insufficient notice

#### Scenario: Rejection without reason
- **WHEN** the head tries to reject a request without giving a reason
- **THEN** the system does not save the rejection

### Requirement: Decision stays visible
The system SHALL show the decision, its date and its reason together with the request at any later time.

#### Scenario: Consult a rejected request
- **WHEN** a user opens a rejected request
- **THEN** the system shows the rejection date and reason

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

### Requirement: A work is lent once at a time
The system SHALL NOT allow the approval of a loan whose dates overlap with the dates of another approved loan of the same work.

#### Scenario: Overlapping dates
- **WHEN** the head of the registrar's office tries to approve a loan from 15 May to 15 August of a work that is approved on loan from 1 March to 1 June
- **THEN** the system refuses the approval
- **AND** shows which loan overlaps

#### Scenario: Consecutive loans
- **WHEN** the head of the registrar's office approves a loan that starts after the end of another approved loan of the same work
- **THEN** the system accepts the approval
