# Spec Delta

## Purpose

The museum can register and review loan requests received from other museums and foundations.

## ADDED Requirements

### Requirement: Register incoming loan requests
The museum SHALL be able to register a loan request received from another museum or foundation.

#### Scenario: Register a museum loan request
- **WHEN** a loan request is received from another museum
- **THEN** the museum can register it in the loan request process

#### Scenario: Register a foundation loan request
- **WHEN** a loan request is received from a foundation
- **THEN** the museum can register it in the loan request process

### Requirement: Review registered loan requests
The museum SHALL be able to review a loan request after it has been registered.

#### Scenario: Review an available registered request
- **WHEN**  a loan request has been registered
- **THEN** the museum can review the request
