# Spec Delta

## Purpose

Records the value the borrower declares for each lent work and the insurance certificates it sends for those works. It also shows, for each work of an approved loan, whether the work can travel as far as insurance is concerned.

## ADDED Requirements

### Requirement: Borrower declares the value of each lent work
The system SHALL allow the borrowing institution to declare a value in euros for each work of a loan whose request has the status "approved". The system SHALL NOT record a declared value for a work of a loan request that is pending or refused.

#### Scenario: Value is declared for a work of an approved loan
- **GIVEN** an approved loan that includes the work with inventory number 2024.017
- **WHEN** the borrower declares a value of 25,000 euros for that work
- **THEN** the declared value of work 2024.017 for that loan is 25,000 euros

#### Scenario: Value is declared for a work of a pending loan request
- **GIVEN** a loan request with the status "pending"
- **WHEN** the borrower declares a value for one of its works
- **THEN** the declared value is not recorded
- **AND** the borrower is told that values are declared only for the works of an approved loan

### Requirement: Insurance certificate names the museum as beneficiary
The system SHALL accept an insurance certificate from the borrower only if it names the Riverside Regional Museum as beneficiary. A certificate that names another beneficiary SHALL NOT be accepted, and the borrower SHALL be told that the museum must be named as beneficiary.

#### Scenario: Certificate names the museum as beneficiary
- **GIVEN** an approved loan with a work declared at 25,000 euros
- **WHEN** the borrower sends an insurance certificate for that work for 25,000 euros, naming the Riverside Regional Museum as beneficiary
- **THEN** the certificate is accepted for that work

#### Scenario: Certificate names the borrower as beneficiary
- **GIVEN** an approved loan with a work declared at 25,000 euros
- **WHEN** the borrower sends an insurance certificate for that work that names the borrower itself as beneficiary
- **THEN** the certificate is not accepted
- **AND** the borrower is told that the certificate must name the Riverside Regional Museum as beneficiary

### Requirement: Work is insured for its declared value
The system SHALL accept an insurance certificate for a work only if it insures that work for at least the work's declared value. A certificate that insures the work for less SHALL NOT be accepted for that work, and the borrower SHALL be told that the work must be insured for its declared value.

#### Scenario: Insured amount equals the declared value
- **GIVEN** a work of an approved loan declared at 40,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary that insures the work for 40,000 euros
- **THEN** the certificate is accepted for that work

#### Scenario: Insured amount is below the declared value
- **GIVEN** a work of an approved loan declared at 40,000 euros
- **WHEN** the borrower sends a certificate naming the museum as beneficiary that insures the work for 30,000 euros
- **THEN** the certificate is not accepted for that work
- **AND** the borrower is told that the work must be insured for its declared value of 40,000 euros

### Requirement: Insurance covers the work from departure until its return
The system SHALL accept an insurance certificate for a work only if its period of cover starts on or before the date the work leaves the museum and ends on or after the date the work is back in the museum.

#### Scenario: Certificate covers the whole time away
- **GIVEN** a work of an approved loan declared at 25,000 euros that leaves the museum on 1 March and returns on 1 September
- **WHEN** the borrower sends a certificate naming the museum as beneficiary for 25,000 euros, valid from 1 March to 1 September
- **THEN** the certificate is accepted for that work

#### Scenario: Certificate covers only the exhibition
- **GIVEN** a work of an approved loan that leaves the museum on 1 March and returns on 1 September
- **WHEN** the borrower sends a certificate valid from 15 March to 15 August
- **THEN** the certificate is not accepted for that work
- **AND** the borrower is told that the cover must run from the work's departure until its return

### Requirement: Works worth less than ten thousand euros need no insurance
The system SHALL NOT require an insurance certificate for a work of an approved loan whose declared value is less than ten thousand euros.

#### Scenario: Work declared below ten thousand euros
- **GIVEN** a work of an approved loan declared at 9,500 euros
- **AND** no insurance certificate has been sent for it
- **WHEN** the registrar's office looks up the insurance of the work on that loan
- **THEN** the work is shown as not requiring insurance

#### Scenario: Work declared at exactly ten thousand euros
- **GIVEN** a work of an approved loan declared at 10,000 euros
- **AND** no insurance certificate has been accepted for it
- **WHEN** the registrar's office looks up the insurance of the work on that loan
- **THEN** the work is shown as requiring an insurance certificate that has not been received

### Requirement: Insurance certificate is due one week after the work arrives
For each work that requires insurance, the system SHALL expect the accepted insurance certificate no later than seven days after the work arrives at the borrower. When that date has passed without an accepted certificate, the system SHALL show the certificate as overdue to the registrar's office.

#### Scenario: Certificate received within the week
- **GIVEN** a work declared at 25,000 euros that arrived at the borrower on 3 March
- **WHEN** an accepted certificate for it is recorded on 8 March
- **THEN** the certificate is not shown as overdue

#### Scenario: Certificate not received after a week
- **GIVEN** a work declared at 25,000 euros that arrived at the borrower on 3 March
- **AND** no accepted certificate has been recorded for it
- **WHEN** the registrar's office looks up the loan on 11 March
- **THEN** the certificate of that work is shown as overdue
