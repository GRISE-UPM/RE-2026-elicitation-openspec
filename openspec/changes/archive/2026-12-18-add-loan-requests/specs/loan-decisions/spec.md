## ADDED Requirements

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
