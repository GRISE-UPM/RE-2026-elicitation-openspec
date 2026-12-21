# Spec Delta

## Purpose

Provides role-based access for the museum's internal registrar staff, curators, conservator, and director according to responsibilities already defined by the loan workflow.

## ADDED Requirements

### Requirement: Internal staff roles
The system SHALL represent internal users in the museum-defined staff roles: registrar staff, curator, conservator, and director.

#### Scenario: Museum staff account is identified
- **WHEN** an internal museum staff member signs in
- **THEN** the system applies the staff member's assigned museum role

#### Scenario: Additional role is proposed
- **WHEN** a role not used by an existing museum responsibility is configured
- **THEN** the system rejects the role as outside the specified internal role set

### Requirement: Registrar staff operational access
The system SHALL allow three registrar office staff roles to perform the operational responsibilities specified for registrar staff.

#### Scenario: Registrar manages loan operations
- **WHEN** a registrar staff member performs a specified registrar operation
- **THEN** the system permits the operation according to the existing loan responsibilities

#### Scenario: Registrar performs final loan approval
- **WHEN** a registrar staff member attempts the head-of-registrar-only approval decision
- **THEN** the system does not treat ordinary registrar staff as the final approver unless that staff responsibility is explicitly assigned

### Requirement: Curator and conservator access
The system SHALL allow four curators to provide the curator input specified in the loan process and SHALL allow the one conservator to perform condition reviews and reports.

#### Scenario: Curator provides loan input
- **WHEN** a curator provides input for a loan review or approval
- **THEN** the system records the curator input without granting final approval authority

#### Scenario: Conservator performs condition review
- **WHEN** the conservator completes a pre-departure or return condition review
- **THEN** the system records the review under the conservator responsibility

### Requirement: Director consultation access
The system SHALL allow the museum director to participate in final loan approval through the consultation responsibility already specified.

#### Scenario: Director consultation is recorded
- **WHEN** the director provides consultation for a pending final approval
- **THEN** the system records the consultation without granting registrar approval authority

### Requirement: No external user accounts
The system SHALL limit user accounts to the specified internal museum staff roles and SHALL NOT create borrowing-institution or other external user accounts.

#### Scenario: External borrower account is requested
- **WHEN** an external borrower requests a system account
- **THEN** the system does not create an account unless a separately authorized capability is introduced
