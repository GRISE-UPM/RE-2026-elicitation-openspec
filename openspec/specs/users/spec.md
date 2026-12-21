# users Specification

## Purpose

Defines who can use the system and with what role, so that the other capabilities know who may do what.

## Requirements

### Requirement: Users and roles
The system SHALL know each user by name and give each one role: head of the registrar's office, registrar's office staff, curator, conservator or director.

#### Scenario: Curator has the curator role
- **GIVEN** a user recorded as a curator
- **WHEN** the user signs in
- **THEN** the system treats them as a curator

### Requirement: Committee members
The system SHALL let a user be marked as a member of the loans committee, in addition to their role. The committee SHALL be the director, one member of the registrar's office (the head or a staff member) and one curator.

#### Scenario: Curator on the committee
- **GIVEN** a curator marked as a committee member
- **WHEN** the curator signs in
- **THEN** the system treats them as a curator and as a committee member

### Requirement: Only known users get in
The system SHALL let only its known users sign in. Each user SHALL sign in as themselves.

#### Scenario: Known user signs in
- **GIVEN** the conservator is a known user
- **WHEN** the conservator signs in with their own details
- **THEN** the system lets them in as the conservator

#### Scenario: Unknown person tries to sign in
- **GIVEN** a person who is not a known user
- **WHEN** they try to sign in
- **THEN** the system refuses

### Requirement: Several users at the same time
The system SHALL let all its users work at the same time.

#### Scenario: Ten users at once
- **GIVEN** all ten users are signed in
- **WHEN** each of them looks at a loan at the same time
- **THEN** each of them sees the loan
