# access-control Specification

## Purpose

Governs simultaneous multi-user access, optimistic edit conflict detection, internal museum user roles and baseline permissions, and auditable director overrides across the loan system.

## Requirements

### Requirement: Simultaneous multi-user access with conflict detection
The system SHALL allow at least 9 authenticated museum users (3 registrar staff, 4 curators, 1 conservator, and 1 director) to read and update records simultaneously without silently overwriting concurrent edits.

#### Scenario: Multiple users edit different loans simultaneously
- **WHEN** two authenticated museum users update two different loan records at the same time
- **THEN** the system persists both updates independently without locking out either user

#### Scenario: Detect conflicting concurrent edits to the same loan
- **GIVEN** two users open the same loan record version concurrently
- **WHEN** the first user saves changes and the second user then submits edits based on the stale version
- **THEN** the system rejects the stale update, preserves the first user's committed data, and prompts the second user to review the latest version

### Requirement: Museum user roles and shared baseline permissions
The system SHALL authenticate each internal user with an assigned museum role (`registrar`, `curator`, `conservator`, or `director`) and SHALL enforce shared baseline operational permissions while enabling curators to view loan history and condition reports of lent artworks.

#### Scenario: Curator views loan history and condition reports
- **GIVEN** a user is signed in with the `curator` role
- **WHEN** the curator opens an artwork that has been lent
- **THEN** the system displays its full loan history and associated condition reports

#### Scenario: Unauthenticated access is denied
- **WHEN** an unauthenticated requester attempts to view or modify any loan or artwork record
- **THEN** the system denies access and requires authentication

#### Scenario: External stakeholders do not hold internal system accounts
- **WHEN** an administrator attempts to assign a system account to an external stakeholder category (borrower, shipping company, insurer, or visitor)
- **THEN** the system restricts account creation to the four internal museum roles (`registrar`, `curator`, `conservator`, `director`)

### Requirement: Auditable director permission override
The system SHALL allow a user with the `director` role to override standard permission restrictions on restricted actions and MUST record every override in an immutable audit trail.

#### Scenario: Director executes a permission override
- **GIVEN** a user is signed in with the `director` role
- **WHEN** the director overrides a standard permission restriction and provides a reason
- **THEN** the system permits the action and records the director's identity, timestamp, affected record, and reason in the audit trail

#### Scenario: Reject director override without a reason
- **GIVEN** a user is signed in with the `director` role
- **WHEN** the director attempts to override a permission restriction without providing a written reason
- **THEN** the system rejects the override and prompts for a justification reason

#### Scenario: Non-director attempts a permission override
- **GIVEN** a user is signed in with a role other than `director`
- **WHEN** the user attempts to invoke a permission override
- **THEN** the system denies the action and logs the unauthorized attempt
