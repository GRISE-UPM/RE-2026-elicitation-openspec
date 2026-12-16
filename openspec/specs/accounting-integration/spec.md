# accounting-integration Specification

## Purpose

Exchanges loan-associated financial information with the accounting system and makes that information available to registrar staff.

## Requirements

### Requirement: Loan-associated financial information is exchanged with accounting
The system SHALL send and receive financial information associated with a loan to and from the accounting system, linking exchanged information to the relevant loan.

#### Scenario: Loan-related financial information is sent to accounting
- **WHEN** loan-related financial information is created or updated in the loan system
- **THEN** the system sends that information with its loan reference to the accounting system

#### Scenario: Accounting returns financial information
- **WHEN** the accounting system returns financial information for a loan
- **THEN** the system associates the information with the relevant loan

### Requirement: Registrar staff can consult loan-related financial information
The system SHALL allow registrar staff to retrieve and view financial information held by accounting for a loan.

#### Scenario: Registrar consults a loan's financial information
- **WHEN** registrar staff request financial information for a loan
- **THEN** the system retrieves the related information from accounting and presents it associated with that loan

#### Scenario: Accounting information is unavailable
- **WHEN** registrar staff request financial information and the accounting system cannot provide it
- **THEN** the system shows an explicit unavailable state and does not present stale information as current
