# Spec Delta

## Purpose

Makes sure every loaned work that needs insurance has a valid certificate, naming the museum and covering the work from its gallery and back to its wall.

## ADDED Requirements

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
A certificate's cover SHALL start no later than the day the work leaves the museum. It SHALL end no earlier than forty-eight hours after the work's return date, when the work can be back on its wall. The system SHALL refuse a certificate whose dates fall short, and say why.

#### Scenario: Cover ends on the return date
- **GIVEN** an approved loan returning on 1 June
- **WHEN** staff record a certificate whose cover ends on 1 June
- **THEN** the system refuses the certificate
- **AND** says the cover must last until at least 3 June

#### Scenario: Cover starts after the work leaves
- **GIVEN** a work with a certificate whose cover starts on 5 March
- **WHEN** staff try to record that the work leaves the museum on 4 March
- **THEN** the system refuses
- **AND** says the work is not insured on that day

### Requirement: Works worth €10,000 or more need insurance to leave
The system SHALL NOT let a work worth €10,000 or more leave the museum unless a certificate for its loan covers it. A work worth less SHALL be able to leave without one. The system SHALL take each work's value from the collections catalogue.

#### Scenario: Valuable work without a certificate
- **GIVEN** a work worth €10,000 on an approved loan, with a condition report and no certificate
- **WHEN** staff try to record that the work leaves the museum
- **THEN** the system refuses
- **AND** says that the work needs an insurance certificate first

#### Scenario: Cheap work without a certificate
- **GIVEN** a work worth €9,999 on an approved loan, with a condition report and no certificate
- **WHEN** staff record that the work leaves the museum
- **THEN** the system records the work as out on loan

### Requirement: Show works whose cover ends too early
The system SHALL show as under-insured any work that needs insurance and whose cover ends less than forty-eight hours after its current return date, for example after an extension, and that is not yet back on display.

#### Scenario: Extension past the cover
- **GIVEN** a work worth €50,000 out on loan, returning on 1 June, with cover until 3 June
- **WHEN** an extension moves the return date to 1 August
- **THEN** the system shows the work as under-insured
