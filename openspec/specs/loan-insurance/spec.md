# loan-insurance Specification

## Purpose

Makes sure every loaned work that needs insurance has a valid certificate, naming the museum and covering the work from its gallery and back to its wall.

## Requirements

### Requirement: Record an insurance certificate
The system SHALL let registrar's office staff record an insurance certificate for an approved loan, with its beneficiary, the works it covers, and the dates its cover starts and ends. The certificate file SHALL be attached to the loan.

#### Scenario: Staff record a certificate
- **GIVEN** an approved loan of one work, returning on 1 June
- **WHEN** staff record a certificate naming the museum, covering the work from 1 March to 3 June
- **THEN** the system keeps the certificate with the loan

### Requirement: The museum is the beneficiary
The system SHALL refuse a certificate that does not name the museum as the beneficiary, and say why.

#### Scenario: Certificate names the borrower
- **GIVEN** an approved loan
- **WHEN** staff record a certificate naming the borrower as the beneficiary
- **THEN** the system refuses the certificate
- **AND** says that the certificate must name the museum as the beneficiary

### Requirement: Cover from the gallery back to the wall
A certificate's cover SHALL run from the moment the work leaves the museum's gallery until it is back on its wall. The system SHALL NOT let a work leave before its cover starts.

#### Scenario: Cover starts after the work leaves
- **GIVEN** a work with a certificate whose cover starts on 5 March
- **WHEN** staff try to record that the work leaves the museum on 4 March
- **THEN** the system refuses
- **AND** says the work is not insured on that day

### Requirement: Works worth €10,000 or more need insurance to leave
The system SHALL NOT let a work worth €10,000 or more leave the museum unless a certificate for its loan covers it. A work worth less SHALL be able to leave without one.

#### Scenario: Valuable work without a certificate
- **GIVEN** a work worth €10,000 on an approved loan, with a condition report and no certificate
- **WHEN** staff try to record that the work leaves the museum
- **THEN** the system refuses
- **AND** says that the work needs an insurance certificate first

#### Scenario: Cheap work without a certificate
- **GIVEN** a work worth €9,999 on an approved loan, with a condition report and no certificate
- **WHEN** staff record that the work leaves the museum
- **THEN** the system records the work as out on loan
